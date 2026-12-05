# 01. 總體架構與開發規範 (Architecture Specification)

## 1. 專案目標

基於 `usememos/memos`（MIT License）進行二次開發，打造一款**「結合社群動態牆閱讀體驗與輕量級卡片筆記（Memos）的個人知識流平台」**。

- **核心原則**：**Zero-LLM（不依賴大型語言模型）**。專注於極致的資訊檢索、高精準中英文搜尋、以及透明可控的演算法推薦。
- **目標客群**：兼顧「開箱即用的大眾用戶（提供興趣禮包）」與「喜歡單一執行檔 / Docker 一鍵自架的極客玩家」。
- **終端策略**：Web 優先，並預留 Tauri v2 封裝為跨平台桌面端（Windows / macOS）的相容性。

## 2. 現有倉庫對齊規範 (Codebase Alignment)

Agent 在修改任何程式碼前，**必須先閱讀根目錄原有的 `AGENTS.md` 與 `CONTEXT.md`**，嚴格遵守 Memos 的架構慣例：

- **`proto/`**：所有新增或修改的 API 必須先在 `.proto` 定義，並透過專案既有的 `buf generate` 指令產生 Go 與 TypeScript 程式碼。
- **`store/`**：所有資料庫操作必須定義在 `store/driver.go` 介面中，並同時實作 `sqlite` 與 `postgres` 版本，Migration 腳本需放進 `store/migration/` 對應目錄。
- **`server/`**：在此實作 gRPC / Connect / REST API Handler、背景 RSS 爬蟲排程器（Worker）與 Meilisearch 同步邏輯。
- **`web/`**：基於現有的 React + TypeScript + Tailwind CSS 架構擴充，複用現有的 `MemoEditor`、Markdown 渲染器與狀態管理機制。

## 3. 新增外部依賴套件 (Dependencies)

- **Go 後端**：
  - `://github.com`（解析 RSS / Atom / JSON Feed）
  - `://github.com`（解析網頁 HTML 擷取乾淨文章全文）
  - `://github.com`（全文檢索與關聯推薦引擎）
- **部署環境**：
  - 需提供優雅降級機制（Graceful Degradation）：若自架用戶未啟動 Meilisearch 容器，搜尋功能需自動降級回資料庫的 `LIKE` / `FTS5` 查詢，確保單一執行檔依然能正常運作。
