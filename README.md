# VanGogh-Mosaico-Hub

**VanGogh-Mosaico-Frame** 專案進度追蹤與 **ESP-Mosaico（ESP32-S31）** 網頁安全燒錄中心（僅含公開靜態網頁、進度摘要、設計預覽與編譯產物，不含私人原始碼）。

## 網頁分頁結構（`docs/index.html`）
- **📦 韌體下載與網頁直寫（`#downloads`）**：由 [`docs/firmware/catalog.json`](./docs/firmware/catalog.json) 驅動，內建 `esptool-js@0.7.1` 原生 **ESP32-S31** Web Serial 燒錄器，強制鎖定 `eraseAll: false` 僅寫入 `main_app (0x210000)` 與選配 `ui_apps (0xf00000)`，完整保留 Vibe Mode、Wi-Fi 設定與 NVS；同時支援本機 `.bin` 拖放測試（BYOF）與 `.irisfw` 下載。
- **📋 專案進度與待辦（`#progress`）**：由 [`docs/firmware/project_status.json`](./docs/firmware/project_status.json) 驅動，呈現整體 Phase 開發進度與「需要使用者親自執行」的操作步驟提醒。
- **🖼️ UI 設計稿與畫作預覽（`#preview`）**：提供 480×480 R60 圓角 UI 確認稿與 20 幅梵谷氣象畫作預覽。

## 發布規範（摘要，詳見 [`AGENTS.md`](./AGENTS.md)）
1. 每次更新 `.bin` 或 `.irisfw` 時，必須同步更新 `docs/firmware/catalog.json` 與 **`docs/firmware/project_status.json`**。
2. 所有顯示時間欄位（`updated_at`、`built_at`）統一使用台灣時間 **`UTC+8`**（`YYYY-MM-DD HH:MM UTC+8`）。
3. 公開倉庫禁止包含私人原始碼、Wi-Fi 密碼、API Key、個人聯絡方式或機密資料。
