# Fork 維護說明

本 repo fork 自 [`Fission-AI/OpenSpec`](https://github.com/Fission-AI/OpenSpec)，
沿用 MIT License 與完整 Git 歷史。

## 為什麼維護 fork

- 保留原作者群持續演進的規範驅動開發（SDD, Spec-Driven Development）核心 CLI 與各 AI 代理工具適配（Claude Code、Cursor、Codex、Windsurf、Devin、Kimi 等）。
- 採 Windows-first 維護：Windows 11 + PowerShell 是主要開發、除錯與完整驗收環境，持續硬化 Windows 原生路徑與端對端相容性。
- 公開入口改以繁體中文為主，英文鏡像放 `README.en.md`。
- 建立可重現的 Windows 開發 gate、維護契約測試，以及逐筆審查的上游追蹤（涵蓋 commit、PR 與 issue 水位）。
- 不發佈第三方 npm 套件取代官方管道，本 fork 專注於高可靠的本機與團隊實踐。

**回貢判準：修的是上游的通用 bug 就送回去；這裡獨創的文件／Windows 維護骨架留在這裡。**
回貢前必須在當次對話取得維護者明確同意；「fork」「建開發環境」「開 PR」都不是同意。

## 與上游的差異

| 項目 | 說明 |
|---|---|
| `README.md` | 繁中主檔；上游英文移到 `README.en.md` |
| `AGENTS.md` | 本 fork 的 AI 維護單一真相源 |
| `NOTICE.md` / `FORK.md` | 來源、授權與同步說明 |
| `tools/dev_check.ps1` | Windows 本機一鍵門禁（格式檢查、依賴檢查、契約測試、Markdown 連結檢查） |
| `tools/bootstrap_dev.ps1` | Windows 本機一鍵環境初始化與驗收 |
| `tools/check_links.py` | 跨文件相對連結與 Markdown 錨點檢查器（零外部依賴） |
| `tools/check_upstream_updates.py` | 比對 upstream 最新 commit、PR 與 Issue 差異 |
| `tools/check_dependency_freshness.py` | 依賴新鮮度與版本追蹤工具 |
| `tools/upstream_baseline.json` | 記錄 fork 當前基線之 commit SHA、日期與分支資訊 |
| `test/fork-hygiene.test.ts` | 契約測試，驗證文件完整性、連結有效性與無上游 PR 規則 |
| `.github/workflows/upstream-check.yml` | 每週對 `upstream/main` 做未審查 commit、PR、issue 水位檢查 |
| `.github/workflows/dependency-freshness.yml` | 每月依賴新鮮度檢查 |
| 產品 Release 工作流閘門 | 上游 `release-prepare.yml` 包含 `if: github.repository == 'Fission-AI/OpenSpec'` 防護，防止誤發 |
| `docs/DECISIONS.md`、`docs/UPSTREAM.md`、`docs/DEVELOPMENT.md` | fork 維護架構、決策與開發文件 |
| `REVIEW.md` | 全庫風險與安全快照 |
| `src/core/shared/command-removal.ts`（`update.ts`、`init.ts` 的 command 檔刪除） | 部分採用上游 #2213 的「不刪使用者改過的 command 檔」：刪除前比對現行產出（忽略 CRLF 與 BOM），不同或為 symlink 就保留並警告；不搬上游的 fingerprint 表與其餘 update 重寫（見 `docs/DECISIONS.md` 2026-11-10）；另在 `openspec/.generated-commands.json` 記下每個產出檔的 SHA-256，內容等於現行產出或等於當時記錄的雜湊才刪（舊模板產出且未改過的檔升級後仍可清掉）；無記錄的舊檔保留並說「無法確認是否由 OpenSpec 產生」；刪除前重 stat（size 與 mtime）只縮小比對與刪除之間的空窗、不能消除：大小不變又落在同一個 mtime 刻度內的編輯（FAT／exFAT 為 2 秒），或落在重 stat 與刪除之間的編輯仍可能遺失；逃出專案的路徑記為 outside-project 不中斷整批；刻意保留下來的 command 檔不算 profile／delivery drift（`profile-sync-drift.ts` 與刪除共用同一判斷），只因 drift 觸發的 config sync 也不覆蓋使用者改過的 SKILL.md（版本升級與 `--force` 仍會重寫） |
| `src/utils/shell-detection.ts` | 採用上游 #2229 的 Windows PowerShell／cmd.exe 判斷（與上游相同）；另多一項上游沒有的：比對 shell 時接受 `.exe` 結尾與反斜線路徑（Git Bash 的 `SHELL=/bin/bash.exe`） |
| `src/utils/task-progress.ts`（`parseTaskLines`） | 移植上游 #2228 的解析部分：換行的任務併成一筆描述（不含上游的任務行號與 docs-lab 文字，fork 尚無該功能）；任務行規則運算式照上游放寬（`1.`／`+`、`[~]` 等未知標記算未完成），避免 archive 對未完成工作顯示「Complete」 |
| `src/utils/spinner.ts`（`createSpinner`） | 所有 ora spinner（status、instructions、new change、templates、init、update、schema、completion）在終端回報 0 欄時關掉動畫、改印純文字；ora 的 `clear()` 在 0 欄會無限迴圈。`validate` 沿用自己的 `canRenderSpinner` 判斷 |
| `.cursor/rules/no-upstream-pr.mdc` | Cursor IDE 機械防線（強制鎖定 SanHsien repo，防止誤開上游 PR） |
| `src/core/templates/workflows/{explore,apply-change,archive-change,continue-change,sync-specs,update-change,verify-change}.ts`（連帶生成的 `skills/openspec-*/SKILL.md` 與 parity hash） | 2026-11-22 提示詞稽核：explore 刪「Think deeply.」、把三條「Don't rush／Don't fake understanding」併成正面陳述；6 個 workflow 的「you MUST prompt for available changes」改成平常語氣。流程與同意閘不變，見 `docs/DECISIONS.md` 2026-11-22 |

產品程式碼在 `src/` 底下，以上游為準；上表列出的檔案除外。

## 分支與 remote

- `origin/main`：SanHsien 維護線，也是唯一長期分支。
- 日常修改在本機跑 gate 後直接推 `origin/main`。
- `upstream/main`：Fission-AI 原始專案，只追蹤、不推送。
- Dependabot 或外部 fork 的變更走 PR，讀 diff 並通過 CI 後再合併。

不要 `git push upstream`。同步方式見 [`docs/UPSTREAM.md`](docs/UPSTREAM.md)。

上游更新英文 `README.md` 時，把新內容併進 `README.en.md`，再把對應段落翻進本 fork 的繁中 `README.md`。

## 換一台電腦怎麼開發

```powershell
git clone https://github.com/SanHsien/OpenSpec.git
cd openspec
# `gh repo clone` 已會加上 `upstream` remote；若沒有：
# git remote add upstream https://github.com/Fission-AI/OpenSpec.git
pwsh -NoProfile -File tools\bootstrap_dev.ps1
```

詳細開發指令與驗收方式見 [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md)。