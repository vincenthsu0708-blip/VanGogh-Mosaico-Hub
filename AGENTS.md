# VanGogh-Mosaico-Hub 工作規則 (AGENTS.md)

本倉庫為公開 GitHub Pages 下載與 ESP-Mosaico 網頁安全燒錄中心（`docs/`），每次上架或更新 `.bin`、`.irisfw` 或開發進度時，AI 必須嚴格遵守以下發布清單：

## 一、 每次發布韌體 `.bin` / `.irisfw` 必做檢查清單 (Release SOP)
1. **ESP-Mosaico 安全分區紅線（防變磚）**：
   - 本頁僅允許寫入 `main_app`（固定偏移 **`0x210000`**，上限 `0xcf0000`）與選配 `ui_apps`（固定偏移 **`0xf00000`**，上限 `0x100000`），且必須維持 `eraseAll: false`。
   - **嚴禁**在網頁端寫入 `0x0` Bootloader、`0x8000` 分區表、`0x9000` otadata、`0xc000` sysmeta、`0x20000` Vibe Mode 或 `0x200000` NVS。
   - 若涉及分區表異動或首次空白板復原，改以 `.irisfw` 並引導使用者於地端透過 `python mosaico.py recover` / `iris system-update` 執行。
2. **產物與校驗更新**：
   - 更新 `docs/firmware/vangogh_frame/` 下的 `vangogh_frame.bin`（及選配 `ui_apps.bin`、`.irisfw`），並清理舊版已淘汰之檔案。
   - 更新 `docs/firmware/catalog.json`：同步檔名、版本號、檔案大小（bytes）、SHA-256 雜湊值與更新說明。
   - 推送前必驗證 `vangogh_frame.bin` 第一位元組為 ESP32 合法映像檔標頭 `0xE9`。
3. **時間格式統一使用台灣時間（`UTC+8`）**：
   - `catalog.json` 的 `updated_at`、`built_at` 以及 `project_status.json` 的 `updated_at` 一律採用 `YYYY-MM-DD HH:MM UTC+8` 格式（不可使用未換算之 UTC）。
4. **強制同步更新專案進度與「需要使用者執行」提醒（`docs/firmware/project_status.json`）**：
   - 每次更新進度或 `.bin` 檔案時，**必須同步更新 `docs/firmware/project_status.json`**（對應網頁「📋 專案進度與待辦」分頁）：
     - 更新 `updated_at`（`UTC+8`）、`branch`、`commit`、`current_version` 與 `summary`。
     - 更新 `phases` 陣列中各階段狀態（`done` / `in_progress` / `planned`）、版本號與最新摘要。
     - 檢視並更新 `user_actions` 陣列，明確列出需要使用者親自執行的操作步驟；已完成項目須標記或移出待辦。
5. **公開倉庫資安紅線**：
   - `VanGogh-Mosaico-Hub` 為公開網站，嚴禁寫入私人原始碼、Wi-Fi 密碼、API Key、個人電話／信箱／LINE ID 或私有名片連結。
6. **驗證與推送**：
   - 推送前必驗證 `catalog.json` 與 `project_status.json` 皆為合法 JSON，且 `catalog.json` 內所有檔案大小與 SHA-256 皆與實際檔案吻合。
