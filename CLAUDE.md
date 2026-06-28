# AI Agent 專案開發指南 (CLAUDE.md)

本專案是用於學習 AI Agent 基本功（EP02：學習 Agent 所要知道的基本觀念以及初始化設定）的練習與知識庫管理專案。

## 三處同步對照表

本專案採用「本地-GitHub-Obsidian」三處同步架構，以確保專案知識庫與程式碼的安全與一致性：

| 類別 | 名稱 / 說明 | 路徑或網址 (URL / Path) |
| :--- | :--- | :--- |
| **本地專案路徑** | Local Project Directory | `d:\2026 AI Agent\AntiGravity\AI Agent 基本功 EP02：學習 Agent 所要知道的基本觀念以及初始化設定` |
| **GitHub 倉庫** | Remote GitHub Private Repository | `https://github.com/harbor0825/gmail.com.git` |
| **Obsidian 資料夾**| Obsidian Vault Directory | `d:\2026 AI Agent\AntiGravity\AI Agent 基本功 EP02：學習 Agent 所要知道的基本觀念以及初始化設定\obsidian` |

---

## Agent 開發與指令指引

當 AI Agent 進入此專案時，請遵守以下規範：

### 1. 常用命令 (Commands)
* **狀態檢查**：使用 `git status` 檢查當前變更。
* **開工同步 (Sync before work)**：
  ```bash
  git pull origin main
  ```
* **收工備份 (Backup after work)**：
  ```bash
  git add .
  git commit -m "docs: sync notes and project configuration"
  git push origin main
  ```

### 2. 程式風格與開發規範
* **語言與語氣**：使用繁體中文（台灣），語氣親切有耐心。
* **資料夾規範**：所有產出的講義、筆記或試卷，請統一存放在 `output` 資料夾中（若不存在請自動建立）。
* **UI/UX 規範**：若涉及網頁或介面，必須使用 RWD（響應式設計），符合現代化友善 UI/UX 標準。
