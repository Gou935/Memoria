# 02. 資料庫與 API 規格 (Database Schema & API Contracts)

## 1. 資料庫擴充 Schema (SQLite & PostgreSQL 通用邏輯)

請在 `store/migration/` 中建立對應的 `LATEST.sql` 與版本升級腳本：

### 1.1 `feed` 表 (全局共用 RSS 訂閱源，節省爬蟲資源)

```sql
CREATE TABLE feed (
  id INTEGER PRIMARY KEY AUTOINCREMENT, -- Postgres 使用 SERIAL PRIMARY KEY
  url TEXT NOT NULL UNIQUE,
  site_url TEXT NOT NULL DEFAULT '',
  title TEXT NOT NULL DEFAULT '',
  description TEXT NOT NULL DEFAULT '',
  icon_url TEXT NOT NULL DEFAULT '',
  last_fetched_at BIGINT NOT NULL DEFAULT 0,
  fetch_error_count INTEGER NOT NULL DEFAULT 0,
  created_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now'))
);
```

### 1.2 `user_subscription` 表 (用戶訂閱關聯與親密度權重)

```sql
CREATE TABLE user_subscription (
  user_id INTEGER NOT NULL,
  feed_id INTEGER NOT NULL,
  custom_title TEXT NOT NULL DEFAULT '',
  affinity_score REAL NOT NULL DEFAULT 1.0, -- 互動親密度分數，預設 1.0
  created_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
  PRIMARY KEY (user_id, feed_id)
);
```

### 1.3 `article` 表 (RSS 文章與全文快取)

```sql
CREATE TABLE article (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  feed_id INTEGER NOT NULL,
  guid TEXT NOT NULL,
  title TEXT NOT NULL DEFAULT '',
  url TEXT NOT NULL DEFAULT '',
  summary TEXT NOT NULL DEFAULT '',
  full_content TEXT NOT NULL DEFAULT '', -- 經 go-readability 解析後的乾淨內文
  cover_image TEXT NOT NULL DEFAULT '',
  published_ts BIGINT NOT NULL DEFAULT 0,
  created_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
  UNIQUE(feed_id, guid)
);
CREATE INDEX idx_article_published_ts ON article(published_ts DESC);
```

### 1.4 `user_article_interaction` 表 (用戶閱讀與互動狀態)

```sql
CREATE TABLE user_article_interaction (
  user_id INTEGER NOT NULL,
  article_id INTEGER NOT NULL,
  is_read INTEGER NOT NULL DEFAULT 0,
  is_bookmarked INTEGER NOT NULL DEFAULT 0,
  read_duration_sec INTEGER NOT NULL DEFAULT 0,
  updated_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
  PRIMARY KEY (user_id, article_id)
);
```

### 1.5 `memo` 表擴充欄位

在現有的 `memo` 表中新增兩個可為空的欄位，支援「引用文章寫筆記」：

```sql
ALTER TABLE memo ADD COLUMN quoted_article_id INTEGER DEFAULT NULL;
ALTER TABLE memo ADD COLUMN quoted_text TEXT DEFAULT NULL;
```

---

## 2. 核心 API 端點設計 (Protobuf / Connect / REST)

請在 `proto/api/v1/` 新增 `rss_service.proto`：

1. **訂閱管理 (`FeedService`)**
   - `SubscribeFeed(url)`: 支援輸入 RSS URL 或一般網頁首頁 URL（後端自動解析 `<link rel="alternate">` 探測 RSS）。若 `feed` 已存在則直接建立 `user_subscription` 並立即觸發一次背景抓取。
   - `ImportOPML(opml_content)`: 批次解析 XML 並建立訂閱。
   - `ApplyStarterPack(pack_id)`: 讀取內建 `starter_packs.json`，一鍵訂閱該分類下的所有推薦來源。
2. **混合動態牆 (`TimelineService`)**
   - `GetTimeline(page_size, page_token, sort_mode, filter)`:
     - `sort_mode`: `CHRONOLOGICAL`（最新時間序）或 `SMART`（智慧親密度排序）。
     - `filter`: `ALL`（文章 + Memos 混排）、`ARTICLES_ONLY`、`MEMOS_ONLY`、`BOOKMARKED`。
     - 回傳統一的 `TimelineItem` 陣列（包含 `type: ARTICLE | MEMO`、對應物件資料、以及若為 Memo 時嵌套的 `quoted_article` 摘要物件）。
3. **互動追蹤 (`InteractionService`)**
   - `RecordArticleInteraction(article_id, action, duration_sec)`: 記錄已讀、收藏或閱讀時長，並同步更新 `user_subscription.affinity_score`（點擊閱讀 `+0.05`、停留超過 30 秒 `+0.1`、引用寫 Memo `+0.3`）。
