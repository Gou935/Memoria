# 專案交接文件

更新日期：2026-12-05

## 1. 專案目標

在既有 Memos 專案上加入：

- RSS / Atom / JSON Feed 訂閱與文章抓取
- 混合 Memo 與文章的動態牆
- 智慧排序與親密度演算法
- 進階搜尋、資料庫降級搜尋與可選 Meilisearch
- Starter Packs、OPML 匯入
- 文章閱讀抽屜、書籤、閱讀互動與引用寫 Memo
- Discovery、Feeds、Starter Packs 前端頁面

核心產品規格位於：

- [總體架構與規範](01_ARCHITECTURE_SPEC.md)
- [資料庫與 API 規格](02_DATABASE_AND_API.md)
- [搜尋與演算法規格](03_SEARCH_AND_ALGO.md)
- [前端 UI/UX規格](04_FRONTEND_UI_UX.md)

## 2. 本次完成範圍

### 2.1 後端與資料層

- 完成 `feed`、`user_subscription`、`article`、`user_article_interaction` schema。
- 完成 SQLite、MySQL、PostgreSQL migration 與 `LATEST.sql`。
- 完成 RSS Worker：
  - 解析 RSS / Atom / JSON Feed
  - 網站首頁 `<link rel="alternate">` 探測
  - 無協定網域自動補上 `https://`
  - Feed 大小上限為 8MB
  - 初次抓取、週期抓取與訂閱後立即抓取
  - Readability 全文擷取
- 完成訂閱、取消訂閱、OPML、Starter Packs、動態牆與文章互動 API。
- 完成 Memo 引用文章欄位的建立、更新與輸出。
- 完成資料庫降級搜尋：
  - `has:memo`
  - `#tag`
  - `from:來源`
  - 一般關鍵字
- 完成可選 Meilisearch HTTP 客戶端、兩個 index 設定與定期同步。
- 完成 RSS Worker 在伺服器啟動時註冊及背景執行。

主要後端檔案：

- [RSS API](../memos/server/api/rss_service.go)
- [搜尋 API](../memos/server/api/search_service.go)
- [RSS Worker](../memos/core/rss/worker.go)
- [RSS Feed URL 探測](../memos/core/rss/discover.go)
- [Feed 解析](../memos/core/rss/fetch.go)
- [Meilisearch 同步](../memos/core/search/meilisearch.go)

### 2.2 前端

- 完成 Discovery 動態牆頁面：
  - 智慧／最新排序
  - 全部／文章／筆記／書籤過濾
  - 無限載入按鈕
  - 動態牆常駐 MemoEditor
  - 500ms Debounce Related Notes
- 完成 Feeds 訂閱管理頁面：
  - 直接輸入或無協定網域
  - RSS 訂閱列表
  - 取消訂閱
  - OPML 表單
- 完成 Starter Packs 頁面。
- 完成 ArticleCard：
  - 標題、來源、時間、摘要、封面
  - Read
  - Quote
  - Bookmark
  - 開啟原始網頁
- 完成 ArticleReaderDrawer 與文字選取引用流程的雛形。
- 完成 Memo 嵌套引用文章卡片：
  - 顯示 `quoted_text`
  - 顯示引用文章標題與來源
  - 點擊開啟 Discovery 閱讀抽屜

主要前端檔案：

- [Discovery 頁面](../memos/web/src/pages/Discovery.tsx)
- [Feeds 頁面](../memos/web/src/pages/Feeds.tsx)
- [Starter Packs 頁面](../memos/web/src/pages/StarterPacks.tsx)
- [ArticleCard](../memos/web/src/components/RSS/ArticleCard.tsx)
- [Memo 嵌套引用卡片](../memos/web/src/components/MemoView/NestedQuotedArticle.tsx)
- [RSS Hooks](../memos/web/src/hooks/useRSSQueries.ts)

## 3. 本機啟動

在專案根目錄執行：

```bash
cd /Users/gou/memorss/memos
corepack pnpm --dir web release
go run -buildvcs=true ./cmd/memos --port 8081
```

瀏覽：

- 首頁：`http://localhost:8081`
- 訂閱管理：`http://localhost:8081/feeds`
- 動態牆：`http://localhost:8081/discovery`
- Starter Packs：`http://localhost:8081/starter-packs`

首次啟動需建立管理員／一般使用者帳號。

## 4. RSS 測試方式

建議先測兩種輸入：

```text
https://feeds.bbci.co.uk/news/rss.xml
gou935.blog
```

預期：

1. 訂閱成功後 `/feeds` 顯示來源名稱與 `1.00` 親密度。
2. `/discovery` 顯示來源卡片與文章摘要。
3. 按 `Read` 可開啟站內閱讀抽屜。
4. 按 `Bookmark` 可切換收藏狀態。
5. 按 `Quote` 可建立帶有 `quoted_article` / `quoted_text` 的 Memo。

已實測：

- BBC RSS 成功抓取 27 篇以上文章。
- `gou935.blog` 成功補上協定並探測到：
  `https://gou935.blog/blog/rss.xml`
- 該 Blog Feed 成功抓取文章 `幽門桿菌`。
- 實測訂閱的 `fetch_error_count` 均為 `0`。

## 5. Meilisearch 測試

Compose 已加入 Meilisearch：

```bash
docker compose -f scripts/compose.yaml up -d
```

相關環境變數：

```text
MEMOS_MEILISEARCH_URL=http://meilisearch:7700
MEMOS_MEILISEARCH_API_KEY=memos-meili-master-key-change-me
```

部署前必須更換預設 Master Key。

正式測試 Compose 時要注意：

- `scripts/compose.yaml` 指向正式 Memos image，不會直接包含目前原始碼中的修改。
- 測試目前原始碼時仍應使用 `go run -buildvcs=true ./cmd/memos --port 8081`。
- 未設定 Meilisearch 時，搜尋會降級使用資料庫查詢。

## 6. 驗證狀態

已通過：

- 前端 232 個測試檔、2118 項測試。
- 前端 lint、TypeScript 與 Biome 檢查。
- 前端 Release build。
- `core/rss`、`core/search`、`server/api`、`server/api/test` 測試。
- Docker Compose config 驗證。
- RSS 實機瀏覽器驗證：
  - 訂閱
  - 文章入庫
  - 動態牆顯示
  - 閱讀抽屜
  - Bookmark
  - Quote 對話框
- Scripts entrypoint 測試單獨通過。

環境限制：

- 前端目前使用 Node.js 22，專案要求 Node.js 24；已有 engine 警告，但不影響目前測試。
- 完整 `go test ./...` 的唯一一次失敗為 scripts entrypoint 在高負載全套並行下被系統 kill；單獨執行已通過。
- 完整前端 suite 必須使用預設隔離模式並給合理逾時；`isolate=false` 不適用於既有 mocks。

## 7. 尚待補強

以下項目仍需後續驗收或實作：

- 在真實 Meilisearch 容器中驗證索引建立、搜尋與降級回復。
- 真實驗證跨段落文字選取及精準 `quoted_text` 定位。
- 完成 Memo 引用卡片點擊後直接開啟站內閱讀抽屜的完整雙向連結。
- 補齊三欄版面中的熱門標籤與本週未讀精選。
- 大量 RSS 源與長時間抓取壓力測試。
- MySQL、PostgreSQL、MariaDB RSS 相容實測。
- 設定完整的瀏覽器截圖回歸與離線模式驗收。

## 8. 注意事項

- 不要提交測試期間產生的 `memos.db`、`memos_prod.db` 或 WAL/SHM 檔案。
- Meilisearch Master Key 不應使用示例值直接部署。
- RSS 訂閱會產生網路請求；若來源回傳超大、慢速或不可解析內容，需要依 Worker 日誌調整。
- 背景同步有非同步更新；訂閱後需稍等立即抓取完成再查詢動態牆。
