# 路線圖

> 本 repo 後續工作的單一真相源。做完一項，就在同一個 commit 刪掉那一列；新工作只加在這裡。
> 現況段的本機與上游審查是 2026-11-10 快照；Dependabot 與 Code Scanning 開啟告警為 0。

## 現況
OpenSpec 提供 AI 開發的規格、提案、實作與歸檔工作流，本線重點是 Windows 原生維護（[README](README.md)、[FORK](FORK.md)）。2026-10-30 在 `main`／HEAD `3f260c7fcaa432ecd65e51bfd42ab0895cb045d2` 接續完成 9 個 OUTDATED 套件的延後裁決與上游 PR／issue 水位推進（見 [裁決記錄](docs/DECISIONS.md#2026-10-30補審上游-5-筆-pr-與-6-筆-issue)）；同日完成 sync／archive 的 delta 集合與寫入防護（支援自訂 id、合法 spec.md 集合、agent 指示層的 containment 要求）與 apply 的告警及 blocked artifact 選擇（warnings 暫停與 missingPrerequisites 依賴集合限制），同步生成鏡像與 parity hashes，通過全套單元測試與 Windows 本機閘門。2026-11-02 清掉上游積壓（commit 到 `27c0515`、PR 到 #2192、issue 到 #2193，採用 #2178 的 Windows 測試逾時，見 [裁決記錄](docs/DECISIONS.md#2026-11-02上游積壓審查commit-6d04a1b27c0515pr-21762192issue-21752193monitored-漂移)）。2026-11-04 完成增量審查至 `2bd5bc3`／PR #2194／issue #2195。2026-11-08 完成 Node 最低支援版本裁決（維持 `>=20.19.0`，條件成立前不跟進破壞性 engines 變更，見 [裁決記錄](docs/DECISIONS.md#2026-11-08決定-node-最低支援版本與遷移條件)）；同日完成上游增量審查至 `0fa4a97`／PR #2213／issue #2216（見 [裁決記錄](docs/DECISIONS.md#2026-11-08上游增量審查commit-2bd5bc30fa4a97pr-21982213issue-21992216monitored-查證)）；2026-11-10 完成增量審查至 `579fcac`／PR #2225／issue #2220，上游 #2213（update 一次升級）已合併但維持延後，`ef170fa` 的觸發條件未成立（見 [裁決記錄](docs/DECISIONS.md#2026-11-10上游增量審查commit-0fa4a97579fcacpr-22172225issue-2220monitored-查證)）；`gh` 實查 Dependabot 與 Code Scanning 開啟告警為 0 筆。

## 近期：可以直接動手

2026-12-15 已審查上游提交至 `f0c26a95`（16 筆）、PR 至 #2435、issue 至 #2436。下一輪從這些水位之後檢查新增項目，並依 `monitored` 清冊補審。見 [裁決記錄](docs/DECISIONS.md#2026-12-15上游增量審查commit-4c2da48f0c26a9)。

| 項目 | 為什麼 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 修共用 `.agents/skills` symlink 時 `openspec update` 來回改寫 skill 內容（上游 issue #2232） | 中期觸發條件「上游合併修正」已成立：#2232 於 2026-11-11 以 COMPLETED 關閉，關閉它的是 #2223（`d97d7e2`，2026-11-11 合併）。但 #2223 是 `feat(skills)!` 的破壞性改版（技能只裝進單一 `.agents/skills`），本 fork 已延後、待維護者決定 skills 安裝模式（`docs/DECISIONS.md` `d97d7e2` 列），所以不能直接取上游修法；要嘛維護者先決定採用 #2223，要嘛在 fork 的 `src/core/shared-skill-target.ts` 自行修所有者推斷。本機沒有 symlink 權限，紅燈測試要在可建 symlink 的環境（例如 CI 的 Windows runner 開發人員模式或 POSIX）跑 | 先寫紅燈測試（`.agents/skills` 指向 `.claude/skills`，連跑兩次 update，檔案應相同），再修所有者推斷；測試綠；`docs/DECISIONS.md` 記下 #2232 已由 #2223 關閉與本 fork 的處理 | Claude Sonnet（採用 #2223 與否由維護者決定） | 2026-11-21 `gh issue view 2232 -R Fission-AI/OpenSpec`（CLOSED／COMPLETED，closedBy #2223）；`gh pr view 2223`（MERGED 2026-11-11T20:13:39Z）；[`docs/DECISIONS.md`](docs/DECISIONS.md) 2026-11-11 上游增量審查 |

## 中期：等條件成立再做
| 項目 | 觸發條件 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 落實 Node 支援政策遷移 | 執行期依賴的 engines 排除 20.19.0，或出現只在 Node 22+ 修補的 CVE | engines、CI／Security 釘版、安裝文件與 chalk ignore 一致；Windows 安裝、`pnpm test`、型別檢查、lint、build 通過，不帶入未授權發布流程 | Codex | docs/DECISIONS.md:618；docs/DECISIONS.md「2026-11-08：決定 Node 最低支援版本與遷移條件」 |
| 獨立規劃 update 重構與 beta skills | 維護者要處理 update 流程，且完成 fork 行為差異盤點 | 對 update、dry-run、verify、模板輸出建立前後對照，保留 Windows CRLF 與路徑邊界回歸，受影響 CLI 與全套測試通過 | Claude Opus | docs/DECISIONS.md:557、632 |
| 重評 symlink 與 REMOVED／RENAMED 語意 | 維護者明確要支援 symlink 目錄，或決定採用上游 #1962 | 專案外目標仍遭拒，合法目標有測試；verify 的刪除／改名案例按批准規格判級，不放寬 confinement 讓測試過關 | Claude Opus | docs/DECISIONS.md:546、555 |
| 重評 ZDOTDIR completion 修補 | 有 ZDOTDIR 使用需求、安排 POSIX 驗收，或要跟進已合併的上游 `05cc75f` | 先定相對 ZDOTDIR 政策，再測絕對／空白／未設定值、安裝與解除安裝往返、舊 home 區塊清理、提示一致及真實 zsh 載入；Windows gate 不代替 POSIX smoke | Codex | docs/DECISIONS.md「2026-10-30：補審上游」；PR #2172（已合併為 `05cc75f`，pinned 在 `b008daa`） |
| 重評 requirement／scenario／decision 穩定 ID | 維護者決定引入 ID，或採用 #1979／beta skills #2134 前 | 先定 ID 與名稱匹配規格，再測無 ID 向後相容、重複 ID、改名與移除 ID；同步 parser、validate、archive 與文件，不引用未重跑的上游歷史數據當本機證據 | 維護者 | docs/DECISIONS.md「2026-10-30：補審上游」；issue #2167 |
| 評估是否啟用上游 branch 軸 | 維護者需要追蹤未連到 PR 的上游分支 | 先定義有限篩選與成本上限，試跑確認不重複列已審 PR；不因 branch 數量直接推進水位 | 維護者 | tools/upstream_baseline.json；深掃報告（2026-10-2x）「待維護者決定」 |

## 刻意不做
| 不做什麼 | 理由 | 什麼情況下重新考慮 |
| --- | --- | --- |
| 因舊 Dependabot 動態 run 失敗重做已解除的安全更新 | 現況以 2026-10-29 `gh` 查詢與目前告警狀態為準 | `gh api repos/SanHsien/OpenSpec/dependabot/alerts?state=open` 回報新告警或目前安裝實際失敗 |
| 散佈 standalone binaries、發布 npm 或部署上游網域 | 發布邊界見 FORK.md；既有功能裁決見 docs/DECISIONS.md:560、618 | 維護者提出自己的發布目標與授權 |
| 自動追進所有上游功能或為 No common ancestor 改寫歷史 | baseline 代表已審，fork 有不同 update 與路徑契約 | 明確功能需求且完成影響評估；歷史變更須另行授權 |

## 維護方式
每週依 [上游流程](docs/UPSTREAM.md) 與 `tools/upstream_baseline.json` 審查 commit／PR／issue；上游紅燈先判斷待審內容，不停用 strict 檢查。
每月檢視依賴新鮮度，安全更新即時重查 `gh api repos/SanHsien/OpenSpec/dependabot/alerts?state=open`；維護變更跑 `pwsh -NoProfile -File tools/dev_check.ps1`，產品變更依 [開發指南](docs/DEVELOPMENT.md) 加跑全套測試。
