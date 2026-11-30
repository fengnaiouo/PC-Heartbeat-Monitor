# PC Heartbeat Monitor（PHM）

> Windows 單機電腦健康與生命週期監測系統規格

- 專案代號：PHM
- 目標平台：Windows 11（第一版）
- 主要語言：Rust
- 部署模式：Standalone
- 通知管道：Discord Webhook、ntfy
- 狀態：規劃規格，尚非實作完成的軟體

## 1. 專案定位

PC Heartbeat Monitor（PHM）是一套安裝於 Windows 電腦的本機監測服務，負責記錄 Agent 心跳、Windows 開關機事件、異常重新啟動與 BugCheck 資訊，並提供本機 Web Dashboard 及 Discord／ntfy 通知。

第一版採用模組化單體（Modular Monolith），以單一 Windows Service 執行核心功能，降低安裝、部署與維護成本。

## 2. 重要架構限制

Standalone 代表監測服務與被監測作業系統位於同一台電腦。若主機突然斷電、硬體故障或整個作業系統停止執行，本機 Agent 無法在事後自行發送通知。

因此分成兩種能力：

1. **本機生命週期通知**：在 Windows 正常關機流程中盡可能記錄並發送關機預告；重新開機後讀取事件記錄，分析上次關機情況。
2. **外部離線通知**：可選擇使用 ntfy 的延遲通知／Dead Man's Switch 類型機制，由外部 ntfy 服務在未收到續期時發出通知。此方式依賴外部服務、網路及正確的延遲通知設定，通知內容應描述為「心跳逾時／設備可能離線」，不可直接斷言為斷電。

若要求在主機斷電後仍可靠地向 Discord 發送離線通知，必須增加另一台持續運作的 Watchdog／Relay（例如 NAS、另一台電腦或雲端服務）。單機 Standalone 本身無法保證此能力。

## 3. 第一版功能範圍

- Heartbeat：週期性更新本機 Agent 活動狀態與基本系統資訊。
- Shutdown：記錄正常關機／重新啟動意圖及可取得的 Windows 關機事件。
- Crash Detection：重新開機後分析 Kernel-Power、EventLog、BugCheck 等事件。
- Reboot：建立新的執行 Session，並關聯前一次 Session 的結束原因。
- Dashboard：本機網頁介面，查看目前狀態、事件、Session、通知及設定。
- Discord：透過 Webhook 發送通知。
- ntfy：透過 HTTP 發送手機推播，支援伺服器端延遲通知策略（需驗證所選 ntfy 服務版本與功能）。
- SQLite：保存設定、事件、Session、通知佇列與通知歷史。

## 4. 建議技術選型

| 層級 | 技術 |
|---|---|
| 語言 | Rust |
| 非同步 Runtime | Tokio |
| HTTP API | Axum |
| HTTP Client | Reqwest |
| 資料庫 | SQLite + SQLx |
| 序列化 | Serde |
| 日誌 | tracing |
| Windows API | windows-rs |
| Windows Service | Windows Service Control Manager（SCM）整合 |
| Dashboard | React + TypeScript |
| 樣式 | Tailwind CSS |
| 設定 | TOML |
| 憑證保護 | Windows DPAPI |

技術套件與 API 在實作前須確認當時穩定版本、Windows 支援狀態及授權條款。

## 5. 預設設定建議

| 設定 | 初始值 |
|---|---:|
| Heartbeat interval | 30 秒 |
| 本機狀態檢查週期 | 5 秒 |
| Dashboard bind | 127.0.0.1 |
| Dashboard port | 18790 |
| Heartbeat 保留期 | 30 天 |
| 通知紀錄保留期 | 90 天 |
| Debug Log 保留期 | 7 天 |
| Session／系統事件 | 預設長期保存 |

以上均應可由設定頁面調整。Heartbeat 是本機 Agent 活動紀錄，不代表本機能監測自身斷電。

## 6. 文件索引

- [架構設計](docs/ARCHITECTURE.md)
- [資料庫設計](docs/DATABASE.md)
- [API 規格](docs/API.md)
- [安全性規格](docs/SECURITY.md)
- [開發 Roadmap](docs/ROADMAP.md)
- [開發代理規範](AGENTS.md)

## 7. 非目標（第一版不做）

- 多主機集中式監控平台。
- 雲端帳號／租戶管理。
- 遠端控制、遠端關機或遠端命令執行。
- 強制提供 CPU/GPU 溫度；感測能力依硬體與驅動而異。
- 保證在本機斷電後由本機直接發送 Discord 通知。
- 以 Event ID 41 單獨判定「突然斷電」。

## 8. 驗收原則

所有故障判斷都要保留原始事件來源與證據。無法確定原因時，使用「原因不明」或「疑似異常離線」，不可將推測呈現為確定事實。
# PC-Heartbeat-Monitor
