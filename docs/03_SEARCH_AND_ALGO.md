# 03. 搜尋引擎與非 AI 推薦演算法 (Search & Discovery)

## 1. Meilisearch 索引架構

建立兩個獨立的 Meilisearch Index，在文章入庫與 Memo 新增/編輯時透過非同步 Worker 寫入：

### Index 1: `memos`

- **Primary Key**: `id`
- **Searchable Attributes (按權重高至低排列)**:
  1. `content` (用戶自己寫的想法權重最高)
  2. `quoted_text` (用戶劃線引用的金句次之)
  3. `tags`
- **Filterable Attributes**: `creator_id`, `tags`, `has_quoted_article`, `created_ts`

### Index 2: `articles`

- **Primary Key**: `id`
- **Searchable Attributes (按權重高至低排列)**:
  1. `title`
  2. `summary`
  3. `full_content`
- **Filterable Attributes**: `feed_id`, `published_ts`

## 2. 進階搜尋語法解析器 (Query Parser)

在後端搜尋服務實作輕量級字串解析器，將用戶輸入的查詢字串拆解為「純關鍵字 `q`」與「Meilisearch `filter` 條件」：

- `has:memo` -> 僅回傳 `memos` 索引結果（或有關聯筆記的文章）。
- `#標籤名稱` -> 轉換為 `tags = "標籤名稱"`。
- `from:來源關鍵字` -> 先從 `feed` 表比對符合的 `feed_id`，再轉換為 `feed_id IN [...]`。
- 其餘文字作為關鍵字進行雙索引混合搜尋（Federated Search），並在回傳結果中啟用 `attributesToHighlight` 標示匹配片段。

## 3. 無 AI 個人化推薦演算法 (Deterministic Algorithms)

### 3.1 智慧動態牆排序公式 (`sort_mode = SMART`)

為避免高頻率更新的新聞網站洗版，動態牆的分數計算公式如下：
$$\text{Score} = \frac{\text{AffinityScore}}{( \text{AgeInHours} + 2 )^{1.5}} \times \text{DiversityPenalty}$$

- `AffinityScore`：該用戶對此訂閱源的親密度（範圍限制在 `0.2` ~ `3.0` 之間）。
- `AgeInHours`：距離文章發布的小時數。
- `DiversityPenalty`：若同一訂閱源在過去 6 小時內已出現超過 3 篇文章，第 4 篇起乘以 `0.5` 的降權係數，確保動態牆資訊多樣性。

### 3.2 寫作時即時關聯 (Contextual Recall)

- 當用戶在前端 `MemoEditor` 輸入文字時（前端做 Debounce 500ms），將當前輸入的內容（去除停用詞後取前 100 字元）發送至 `/api/v1/search/related`。
- 後端以該段文字作為 Query 搜尋該用戶的歷史 `memos` 與已讀 `articles`，取相關性最高的前 5 筆回傳，顯示於右側邊欄，協助用戶在寫作時自然發現舊筆記並建立連結。
