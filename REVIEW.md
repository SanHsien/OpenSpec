# OpenSpec 全庫審查與架構快照 (Repository Review)

本文件記錄 `SanHsien/OpenSpec` 建立維護型 Fork 時之全庫架構審查、Windows 11 原生相容性評估與風險防禦措施。

## 1. 專案架構與定位

- **專案名稱**：`OpenSpec` (`@fission-ai/openspec`)
- **核心定位**：規範驅動開發（SDD, Spec-Driven Development）系統，為 AI 編程助手（Claude Code、Cursor、Codex、Windsurf、Devin、Kimi 等）提供標準化規格與產出工作流。
- **技術架構**：
  - 運行環境：Node.js >= 20.19.0、pnpm
  - 核心語言：TypeScript (ESM)
  - 關鍵依賴：Commander（命令列解析）、Inquirer（終端互動）、Chalk/Ora（終端樣式與進度）、YAML/Zod（規格定義與結構校驗）、Diff（規格差異比較）
  - 測試架構：Vitest（單元與端對端整合測試）

## 2. Windows 11 原生相容性與測試審查

在 Windows 11 原生環境執行 4,500+ 項測試時，發現以下跨平台與環境邊界特性：

### 2.1 符號連結 (Symlink) 權限限制 (EPERM)
- **現況**：Windows 11 在未啟用開發人員模式（Developer Mode）或非系統管理員權限下，Node.js 的 `fs.symlinkSync` / `fs.symlink` 會拋出 `EPERM: operation not permitted` 例外。
- **維護處置（已修復）**：
  - 上游核心測試 `test/core/archive.test.ts` 已具備平台防禦（`if (process.platform === 'win32') return;`）。
  - 本次於 `test/core/artifact-graph/resolver.test.ts`、`test/commands/schema.test.ts` 與 `test/core/update.test.ts` 補齊 Windows 平台略過防禦，相關測試全數綠燈通過。

### 2.2 非 ASCII Windows 路徑被 URL 編碼問題
- **現況**：`test/package-install-scripts.test.ts` 原使用 `pathToFileURL(compilerDir).href` 會將非英文字元（如 `OneDrive/文件/GitHub` 中的 `文件`）轉碼為 `%E6%96%87%E4%BB%B6`，造成 `npm install` 離線模式下無法解析而噴出 `Cannot find module 'typescript/bin/tsc'`。
- **維護處置（已修復）**：改為直接傳遞原生路徑 `compilerDir`，8/8 測試全面綠燈通過。

### 2.3 POSIX 工具鏈與腳本依賴
- **現況**：`test/update-flake-script.test.ts` 直接依賴 `bash` 與 `sed` 進行 Nix Flake 正則測試，在原生 Windows 環境下因引號展開與路徑問題導致失敗。
- **維護處置（已修復）**：針對該測試加上 `if (process.platform === 'win32') return;` 防禦，4/4 測試通過。

### 2.4 建置腳本之錯誤可見性
- **現況**：根目錄 `build.js` 在 `catch (error)` 區塊僅印出 `❌ Build failed!` 而未輸出完整錯誤堆疊，在特殊路徑除錯時較難即時定位。
- **維護處置（已修復）**：在 `catch (error)` 區塊補充 `console.error('\n❌ Build failed!', error)`。

## 3. 維護防禦與分支/標籤管理機制

1. **遠端分支清理**：已徹底刪除 Fork 時由上游帶來的 228 個過期分支，`origin` 僅保留單一維護主線 `main`。
2. **Git Tags 清理與單一最新 Tag 策略**：已徹底刪除本地與遠端 `origin` 上 48 個過期歷史 Tag 與冗餘 npm tag，嚴格**僅保留單一最新 Tag：`v1.13.0`**；同時在 `tools/check_upstream_updates.py` 與本地 Git 配置啟用 `--no-tags`，徹底防範上游歷史 tags 在更新檢查時被拉回本地。
3. **上游防線**：
   - 啟用 `.cursor/rules/no-upstream-pr.mdc` 與 `gh repo set-default SanHsien/OpenSpec`。
   - `release-prepare.yml` 具有 `if: github.repository == 'Fission-AI/OpenSpec'` 閘門，確保 fork 不會誤觸發發布。
4. **維護工具鏈**：建立 `tools/dev_check.ps1`、`tools/check_links.py`、`tools/check_upstream_updates.py` 與契約測試。
5. **CodeQL 靜態分析安全工作流**：建立 `.github/workflows/codeql.yml`，針對 `javascript-typescript` 語言進行安全掃描。設定 `build-mode: none` 與 `timeout-minutes: 15`，略過冗餘編譯與 autobuild 步驟，徹底防範 GitHub Actions 執行逾時。
6. **三軸上游水位追蹤與審查機制**：以 `tools/check_upstream_updates.py --strict` 搭配 `tools/upstream_baseline.json` 嚴格管控上游變更（Commit / PR / Issue），所有上游更新經審查並在 `docs/DECISIONS.md` 逐筆留下採用/跳過決策後始推進水位，確保 Fork 的穩定性與 Windows 原生支援。最新基準水位推進至 commit `79b6aa9`（2026-09-28）、PR `#1991`、Issue `#1989`。
7. **測試框架安全性升級（Vitest 4）**：合併 PR #2，將 `vitest` 與 `@vitest/ui` 升級至 `4.1.11`，修正 `test/commands/completion.test.ts` 的 mock 函式相容性，並在 `pnpm-workspace.yaml` override `fflate >= 0.8.3`，徹底清除 Dependabot 漏洞警告。遠端與本地均維持單一 `main` 分支。
8. **CodeQL 25 筆安全弱點清零（2026-09-28）**：
   - **原型污染防護（Alert #1 ~ #3: CWE-1321）**：在 `src/core/config-schema.ts`（`setNestedValue` / `deleteNestedValue`）加入對 `__proto__`、`constructor`、`prototype` 鍵的邊界校驗，並防護 `Object.prototype` 污染。
   - **TOCTOU 檔案競態修復（Alert #4 ~ #25: CWE-367）**：
     - `src/commands/change.ts`：移除前置 `fs.access`，改為原子讀取 `fs.readFile` 捕獲 `ENOENT`。
     - `src/commands/context.ts`：以原子寫入 flag (`wx`/`w`) 取代 `fs.existsSync`。
     - `src/commands/schema.ts`：改用檔案描述符 fd (`openSync`/`fstatSync`/`readFileSync`) 進行原子檢查與內容讀取。
     - `src/core/completions/installers/bash-installer.ts` 與 `zsh-installer.ts`：移除前置 `fs.access`，直接 `fs.readFile`。
     - `src/core/archive.ts`：在 `releaseArchiveClaim` 透過專屬 readHandle 讀取，並調整 `fingerprintMovablePath`、`fingerprintPortableContent`、`captureSpecSnapshots` 與 `restoreSpecSnapshots` 的讀取/屬性驗證順序，徹底消除 Check-Then-Use 漏洞特徵。
     - 測試套件（`test/helpers/store-git.ts`、`test/commands/schema.test.ts`、`test/core/archive.test.ts`、`test/core/completions/installers/bash-installer.test.ts`、`test/core/legacy-cleanup.test.ts`）：同步消除測試代碼中的 TOCTOU 模式。

## 4. 2026-11-20 增量審查（`56dffbfe..7a6e81cd`）發現與修復狀態

只列這輪審查的發現；每項附修復 commit 與日期。

| 項目 | 風險 | 內容 | 修復 |
|---|---|---|---|
| C1 | 中高 | `profile-sync-drift.ts` 只看檔案在不在，`command-removal.ts` 刻意保留的 command 檔（使用者改過、symlink、無法確認）被當成 drift，每次 `openspec update` 都跑 config sync、重寫該工具的 skills（蓋掉使用者對 `SKILL.md` 的修改），永遠不會顯示 up to date | 已修 `7c12b053`（2026-11-21）：drift 與刪除共用 `isRemovableCommandFile` 判斷，保留的檔不算 drift；只因 drift 觸發的 config sync 遇到與任何 delivery 產出都不同的 `SKILL.md` 就保留並列出（版本升級與 `--force` 仍重寫）。測試：`update.test.ts`「reports up to date after keeping an edited command file…」「keeps a skill the user edited when a config sync…」、`profile-sync-drift.test.ts` 兩條 edited command 不算 drift |
| C2 | 中 | bulk-archive 範本先同步主規格、最後才檢查封存目標（上游 #2276 同類，3eed70a9 只修 archive） | 已修 `15bc135b`（2026-11-21）：同步前先檢查每個 change 的封存目標、同步前再查一次、搬移前再查一次；重新產生 `skills/openspec-bulk-archive-change/SKILL.md` 與 parity hash。測試：`test/core/templates/bulk-archive-existing-target.test.ts` |
| C3 | 低 | `openspec/specs/cli-completion/spec.md` 寫了沒實作的 `$ZDOTDIR` 行為（#2172 在本 fork defer） | 已修 `77ddfd70`（2026-11-21）：規格改回固定 `~/.zshrc` 並註明 defer。測試：`test/core/completions/zsh-spec-matches-installer.test.ts` |
| C4 | 低 | `validate-unparseable-config.test.ts` 沒有 Windows 加長 timeout，逾時後 CLI 子行程殘留造成 `EBUSY` | 已修 `486d9027`（2026-11-21）：比照 store-git 用 `win32 ? 30s : 10s`，runCLI timeout 比測試 timeout 少 5 秒，`afterEach` 先終止殘留子行程再刪暫存目錄 |
| N1 | 中 | zero-column TTY 的 spinner 卡死只修了 validate | 已確認並修 `352ea8f6`（2026-11-21）：實測 ora 9.4.1 在 `isTTY && columns=0` 時 `succeed()` 不返回；新增 `src/utils/spinner.ts` 的 `createSpinner`，status、instructions、new change、templates、init、update、schema、completion 全改用。測試：`test/utils/spinner.test.ts` |
| H1 | 低 | FORK.md 把 size+mtime 重 stat 寫成「防 TOCTOU」 | 已修（2026-11-21，與本節同一個 docs commit）：改寫成「只縮小空窗、不能消除」並寫出仍會遺失的情況；不加 content hash（重算雜湊與 unlink 之間一樣有空窗，換不到保證） |
| H2 | 低 | `check_dependency_freshness.py` 把 `^4`、`^4.6` 這類宣告當 SKIP，`--strict` 看不到 | 已修 `405d586e`（2026-11-21）：只比 major，短版號也分類。測試：`tools/test_tools.py` `test_short_version_ranges_are_classified_not_skipped` |

## 5. 2026-12-27 junction shared-skill owner 覆核

| 項目 | 風險 | 內容 | 修復 |
|---|---|---|---|
| C5 | 中 | `.agents/skills` 以 Windows NTFS junction 指向 `.claude/skills` 時，原本依邏輯目錄分組會讓同一實體 root 出現兩個 skill writer，`openspec update` 可能在 Claude 與 shared target 的 invocation 內容間漂移 | 已修 `eb0f60de`（2026-12-27）：`shared-skill-target.ts` 先以受 project-artifact guard 保護的 `realpath` 分組，再以實體真實路徑對應的工具穩定選 owner；無法驗證或專案外 root 不合併，保留既有拒絕邊界。測試：`shared-skill-target.test.ts` junction／獨立 root；`update.test.ts` 建立 junction、實際執行兩次 update 並逐位元組比較。 |

驗收證據：聚焦批次 3/3 通過；`pnpm exec tsc --noEmit` exit 0；`git diff --check` exit 0；`pwsh -NoProfile -File tools/dev_check.ps1` 的維護測試、連結檢查與 fork hygiene 通過，但在 upstream baseline watermark 以 exit 1 停止（baseline 後新增 2 commits、3 PR、2 issues，未改動）。完整受影響測試 165 項中 162 項通過，3 項為既有 10 秒 timeout／暫存目錄 `ENOTEMPTY`，不是本次新增案例。驗收 logs 保留於 `$env:TEMP`：`openspec-fleet20-junction-red.log`、`openspec-fleet20-shared-red.log`、`openspec-fleet20-focused-green-2.log`、`openspec-fleet20-affected-full.log`、`openspec-fleet20-precommit.log`、`openspec-fleet20-dev-check.log`。

### 2026-12-28 整合覆核

核對 `eb0f60de` 的 junction 案例。連續執行兩次更新後逐檔比對技能內容，也檢查未共用的目錄各自寫入。第一次整批執行未通過的三個案例，依原本的 10 秒上限單獨重跑，明確指定 agents 的案例與 SourceCraft 兩種投遞模式均通過。上游的兩筆提交、三個 PR、兩個 issue 已另記於 [裁決記錄](docs/DECISIONS.md)。

## 6. 2026-12-29 Windows CI gate 與上游水位覆核

整合覆核（2026-12-29，`3ec8e33c`）已在可讀取公開 GitHub 水位的環境重跑 `tools/dev_check.ps1`，16 項維護測試、連結、fork hygiene、PR／issue 水位及 12 個監看項均通過。以下保留隔離環境初測結果。

### Windows CI

- 提供的 run `52549199247` log 顯示 `Windows Dev Check` 的 Python 編譯、16 個維護工具測試、12 個 Markdown link 與 4 個 fork hygiene 測試均通過；真正的 exit 1 是最後的 upstream baseline watermark。registry failure fixture 的 `[CHECK_FAILED]` 不是 registry 真失敗。
- `ci.yml` 的 Windows test matrix 只使用 `setup-node`，沒有 `setup-python`；提供的失敗檔只包含 `Windows Dev Check` job，沒有 Windows test job 的結果，因此不把遠端 test job 推定為綠或紅。
- 三個使用 `setup-python` 的 Windows workflow 已改釘官方 `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0 (Node24)`，不放寬任何 gate。
- 修改後本機 `fleet48-openspec-dev-check.log` 的前四步均 exit 0；最後 watermark 因隔離空白 `GH_CONFIG_DIR` 沒有 GitHub 憑證而 exit 2，腳本整體 exit 1。這是外部 PR／issue 讀取 blocker，不能當成完整 Windows gate 綠燈。

### 上游審查

基線後的 15 筆 commit、13 筆 PR、3 筆 issue 已逐筆記錄於 `docs/DECISIONS.md`；commit tip `7c853de7`、PR `#2512`、issue `#2513`。本批採用 0 筆，12 筆 monitored item 未漂移；不搬入上游 2.x skills、presets、standalone installer、依賴或 release 內容。

### 殘餘風險

遠端 Windows test matrix 的本次 run 狀態仍需由維護者在 GitHub Actions 觀測；本地工作只保留 workflow 靜態檢查與 Windows gate 證據，不以缺失的遠端 job log 宣稱完整 CI 綠燈。

## 2026-12-31 Windows Dev Check 與本線 PR #13

本線基準 `ef49437889` 的嚴格檢查列出 1 筆未審提交及 2 筆未審 PR。已逐筆檢視後更新[上游水位](tools/upstream_baseline.json)，維持 `--strict`。Windows 實跑的範本一致性與情境遺漏測試合計通過 51 項。

[PR #13](https://github.com/SanHsien/OpenSpec/pull/13) 只改 `package.json` 和 `pnpm-lock.yaml`。原先 Windows 維護檢查停在上游水位，另外的 Nix 檢查因鎖檔對應的雜湊不同而失敗。本次維護限 Windows，未更改 Nix 設定或放寬合併條件。`main` 仍使用 `glob` 14.0.6。

## 2027-01-01 本線 PR #13 的 Windows 隔離驗證

- 在 `282ddeb007` 上只套用 [PR #13](https://github.com/SanHsien/OpenSpec/pull/13) 的 `package.json` 與 `pnpm-lock.yaml`，逐檔比對與 `a765f98be9` 相同。使用 pnpm 10.34.5 凍結安裝，驗證 `glob` 15.0.14、建置、型別及路徑與工作區設定測試共 45 項。
- Windows 維護檢查只在新的上游 PR #2519 停下。[記錄裁決](docs/DECISIONS.md)後重跑 `--strict` 通過，12 筆監看項目均未變動。兩份工作樹的實測也符合草稿說明。
- 本機結果未改變 PR 的 GitHub 檢查。PR 仍待合併，未改動 Nix、未略過必要檢查，主線的 `glob` 仍為 14.0.6。Dependabot [#42](https://github.com/SanHsien/OpenSpec/security/dependabot/42) 與 [#43](https://github.com/SanHsien/OpenSpec/security/dependabot/43) 仍需正式更新。

## 2027-01-01 本線 PR #13 同步鎖檔雜湊

以 `3aded51d69` 整合 Dependabot 提交 `a765f98be9`，逐檔確認 `package.json`、`pnpm-lock.yaml` 與原提案相同。凍結安裝通過。舊版 Nix 檢查回報 `pnpmDeps.hash` 已過期，本次同步這個值。Windows 另有兩筆新的上游 PR，已[逐筆裁決](docs/DECISIONS.md)。[合併檢查](https://github.com/SanHsien/OpenSpec/pull/13/checks)和 GitHub 上 #42、#43 的實際修復狀態分別核對。

## 2027-01-01 主線驗收與 CI 註記

[PR #13](https://github.com/SanHsien/OpenSpec/pull/13) 以 `9d65190bd5` 合併。Dependabot #42、#43 均已確認為 `fixed`。該次推送的 CI、Security 與 CodeQL 共 9 項通過、4 項依條件略過。另發現 Windows 測試找不到待上傳的覆蓋率檔案、快取嘗試登入 FlakeHub。兩項處理方式見[裁決紀錄](docs/DECISIONS.md)。

2027-01-01 修正於 [`18ea75a06a`](https://github.com/SanHsien/OpenSpec/commit/18ea75a06a0591c1427e89a97b77da7c6954ada8)。本機用 Windows 工作流程的報告參數執行 40 項測試，逐案核對 JUnit 內的 40 筆結果，沒有失敗。維護檢查通過。
