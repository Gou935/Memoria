# 04. 前端三欄式社群介面與互動設計 (Frontend UI/UX)

## 1. 整體版面佈局 (Three-Column Social Layout)

改造 `web/src/layouts/`，在桌面端（`lg` 以上視窗）採用類似 X (Twitter) / Threads 的三欄式置中佈局（最大寬度 `1280px`），手機端自動收合為底部導航列：

- **左欄 (`240px` 固定寬度 - 導航區)**：
  - Logo 與快速「發 Memo」主按鈕。
  - 導航選單：`動態牆 (Home)`、`我的筆記 (Memos)`、`稍後閱讀 (Bookmarks)`、`訂閱管理 (Feeds)`、`探索禮包 (Starter Packs)`。
- **中欄 (`600px ~ 680px` 彈性寬度 - 核心動態流)**：
  - **頂部黏性標題列 (Sticky Header)**：顯示頁面標題，右側放置**演算法切換拉桿**（`[智慧推薦]` / `[最新時間]`）與內容過濾標籤（`全部` / `文章` / `筆記`）。
  - **快速發文框**：常駐於動態牆最上方，複用 Memos 原生編輯器，支援 `Cmd/Ctrl + Enter` 快速發布。
  - **混合卡片流 (Timeline Stream)**：使用無限滾動（Infinite Scroll）載入 `TimelineItem`。
- **右欄 (`320px` 固定寬度 - 探索與脈絡區)**：
  - **全局搜尋框**：支援即時下拉提示與進階語法（`has:memo`、`#tag`）。
  - **動態脈絡面板 (Context Panel)**：
    - 平常顯示「熱門標籤 (`#Tags`)」與「本週未讀精選」。
    - **當用戶正在輸入 Memo 時**：自動切換為「相關舊記憶（Related Notes）」，即時顯示與當前打字內容相關的歷史筆記與文章卡片，點擊可一鍵插入雙向連結。

## 2. 核心元件互動規範

### 2.1 `ArticleCard` (動態牆上的文章卡片)

- **視覺結構**：頂部顯示 RSS 網站 Favicon、來源名稱、相對時間（如 `2小時前`）；中間顯示文章標題（粗體）、2～3 行摘要文字與右側圓角縮圖（若有 `cover_image`）。
- **互動操作列**：
  - `閱讀全文`：點擊後不跳轉外部網站，而是從右側滑出 **`ArticleReaderDrawer`（站內無廣告閱讀抽屜）**，渲染 `full_content`。
  - `引用寫筆記 (Quote)`：點擊後開啟引用編輯彈窗，下方附帶文章預覽卡片，用戶輸入想法後發布為一則帶有 `quoted_article_id` 的 Memo。
  - `收藏 (Bookmark)` & `開啟原網頁`。

### 2.2 `ArticleReaderDrawer` 與「劃線引用」功能

- 在站內閱讀抽屜中閱讀文章時，監聽文字選取事件（`window.getSelection()`）。
- 當用戶反白選取超過 5 個字元時，在選取範圍上方顯示浮動工具列（Floating Popover）：**`「引用此段寫 Memo」`**。
- 點擊後開啟 `MemoEditor`，自動將選取的文字填入 `quoted_text` 並關聯該 `article_id`，讓用戶實現「邊讀邊記、無摩擦輸出」。

### 2.3 `MemoCard` (時間軸上的筆記卡片)

- 保留 Memos 原生 Markdown 渲染與圖片燈箱。
- 若該 Memo 包含 `quoted_article_id`，在筆記正文下方渲染一個帶邊框的**嵌套文章卡片（Nested Quote Card）**；若有 `quoted_text`，則在嵌套卡片內以引述樣式（左邊框強調線）顯示該段劃線原文，點擊嵌套卡片可直接開啟該文章的閱讀抽屜。
