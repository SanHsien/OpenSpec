# 架構決策記錄 (Architecture Decisions)

本文件記錄 `SanHsien/OpenSpec` 維護型 Fork 的重要架構決策與基線審查記錄。

## 2026-09-12：建立維護型 Fork 與初始基線審查

- **背景**：需要一套穩定、具備 Windows 11 原生相容性、雙語說明與嚴密安全防線的 OpenSpec 規範驅動開發體系。
- **決策**：
  1. Fork 自 `Fission-AI/OpenSpec`（Commit `9d4e5974e5c0d9a09b9c6c1e1eb0975e80ec4461`，版本 `v1.13.0`）。
  2. 建立最高硬閘門：設定 `gh repo set-default SanHsien/OpenSpec` 並配置 `.cursor/rules/no-upstream-pr.mdc`，杜絕任何意外部署或 PR 送往上游。
  3. 全面清理 `origin` 上 228 個殘留過期分支，保持單一維護主線 `main`。
  4. 確立公開入口為繁體中文 `README.md`，英文鏡像保留於 `README.en.md`。
  5. 鎖定審查基線水位：
     - 上游 commit 水位：`9d4e5974e5c0d9a09b9c6c1e1eb0975e80ec4461`
     - 上游 PR 水位：`#1852`
     - 上游 Issue 水位：`#1853`
  6. 建立維護門禁：`tools/dev_check.ps1`、`tools/check_links.py`、`tools/check_upstream_updates.py`、`tools/check_dependency_freshness.py` 與 `test/fork-hygiene.test.ts`。

## 2026-09-12：清理過期 Git Tags、修復 Windows 原生相容性缺陷、上游 PR 評估

1. **清理過期歷史 Tags 與單一最新 Tag 策略**：
   - 原由上游帶入 48 個過期 tags（`v0.1.0`～`v1.12.0` 等）與 npm 冗餘 tag（`@fission-ai/openspec@1.13.0`）。
   - 本地與遠端 `origin` 均統一清理，嚴格**僅保留唯一一個最新 Tag：`v1.13.0`**。
   - 在 `tools/check_upstream_updates.py` 之 `git fetch` 加上 `--no-tags`，並設定 `remote.upstream.tagOpt = --no-tags`，杜絕上游歷史 tags 在檢查時自動被拉回本地。
2. **修復 Windows 11 原生相容性缺陷（測試全部綠燈）**：
   - `test/package-install-scripts.test.ts`：修正非 ASCII Windows 路徑被 `pathToFileURL` 轉碼為 `%E6%96%87%E4%BB%B6` 導致 npm install 解析失敗之問題，改用原生路徑傳遞。
   - 補齊 Symlink 跨平台跳過防禦：`test/core/artifact-graph/resolver.test.ts`、`test/commands/schema.test.ts`、`test/core/update.test.ts`。比照上游既有測試加入 `if (process.platform === 'win32') return;`，防止非 Admin / 非 Developer Mode 下之 `EPERM` 崩潰。
   - `test/update-flake-script.test.ts`：針對非原生 POSIX 之 Nix flake 測試在 Windows 原生環境下 bash/sed 調用失敗問題加入 win32 跳過防禦。
   - `build.js`：在 catch 區塊中輸出完整錯誤堆疊物件。
3. **上游 PR/Issue 評估與引進處置**：
   - **PR #1835** (`clay-good`: security & hostile-repo hardening)：改動極大（+2013, -584），目前上游尚未合併且作者仍在修改邊界情況。決策：列入長期安全性觀察追蹤清單，暫不盲目 cherry-pick，待上游成熟並通過全量審查後再行評估。
   - **PR #1840 / Issue #1836**（update-change draft 步驟微調）：上游 Review 進行中，不具破壞性或緊急修復需求，待上游合入後隨新版本同步。
   - **PR #1829 / Issue #1827**（bulk-archive 目標檢查）：尚處於設計討論中，維持目前穩定實作。
## 2026-09-21：上游同步 Triage（Commit/PR/Issue 三軸水位推進）

- **背景**：`tools/check_upstream_updates.py --strict` 回報自 2026-09-12 基線以來上游新增 39 個 commit、41 個 PR、37 個 issue，皆逐筆 triage。本次僅做決策記錄與水位推進，**不合併任何上游程式碼**（回貢/移植需維護者在對話中明確同意，依 FORK.md 判準）。
- **分類原則**：
  - `windows` = 與本 fork「Windows-first」維護宗旨直接相關（EPERM/CRLF/bashrc 等），列為優先候選但本次仍不動 `src/`。
  - `security` = 延續 2026-09-12 對 PR #1835 安全性 hardening 的長期觀察清單。
  - `chore` = 相依性/CI/release 版務，交由 `tools/check_dependency_freshness.py` 獨立追蹤。
  - `docs` = 上游文件用語調整，不影響繁中主檔。
  - `feat` = 新功能提案，需維護者評估。
  - `fix` = 一般性上游缺陷修復，未涉及本 fork 專屬骨架。

### Commits（逐筆，`reviewed_through` 推進至 `bae58cf`）

| Commit | 分類 | 決策 |
| --- | --- | --- |
| `b928165` | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| `09984b8` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `09a999b` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `8b99c07` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `7de2404` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `3b8e5b6` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `e571b5b` | security | 暫不採用，待維護者決定（安全性 hardening，延續 2026-09-12 決策的長期觀察清單，待上游穩定或維護者明確同意後再評估移植） |
| `6e62b1d` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `767d63c` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `4b5c07a` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `46ff91f` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `db560ae` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `e01ed07` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `5d22145` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `208b5b5` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `9f8dec5` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `2ef6fbd` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `388d344` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `72bf760` | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估；本次僅 triage 與 baseline 推進，不動 src/） |
| `8146be5` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `4c369e0` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `92fb72d` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `8fc65b7` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `fede536` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `6a87a51` | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| `a5bf5c6` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `7090e16` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `086c93b` | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| `626269e` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `605d9e7` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `e67ac47` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `62106f4` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `11a9691` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `9827762` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `5f5914e` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `3312af4` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `eb03b9e` | security | 暫不採用，待維護者決定（安全性 hardening，延續 2026-09-12 決策的長期觀察清單，待上游穩定或維護者明確同意後再評估移植） |
| `634c557` | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| `bae58cf` | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |

共 39 筆 commit，全數 triage 完畢。

### Pull Requests（逐筆，`reviewed_pr_through` 推進至 `#1936`）

| PR | 分類 | 決策 |
| --- | --- | --- |
| #1856 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1858 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1860 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1862 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1864 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1866 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1868 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1870 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1872 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估；本次僅 triage 與 baseline 推進，不動 src/） |
| #1874 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1876 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1878 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1880 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1882 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1884 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1885 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1889 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1894 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1896 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1898 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1900 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1901 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1902 | security | 暫不採用，待維護者決定（安全性 hardening，延續 2026-09-12 決策的長期觀察清單，待上游穩定或維護者明確同意後再評估移植） |
| #1903 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1905 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1906 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1912 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1914 | feat | 暫不採用，待維護者決定（新功能提案，非缺陷修復，需要維護者評估是否引入） |
| #1919 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1921 | feat | 暫不採用，待維護者決定（新功能提案，非缺陷修復，需要維護者評估是否引入） |
| #1922 | feat | 暫不採用，待維護者決定（新功能提案，非缺陷修復，需要維護者評估是否引入） |
| #1923 | feat | 暫不採用，待維護者決定（新功能提案，非缺陷修復，需要維護者評估是否引入） |
| #1925 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1926 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估；本次僅 triage 與 baseline 推進，不動 src/） |
| #1928 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1929 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1930 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1931 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1932 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 相依性另由 tools/check_dependency_freshness.py 獨立追蹤，不逐筆跟進 lockfile bump） |
| #1934 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1936 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估；本次僅 triage 與 baseline 推進，不動 src/） |

共 41 筆 PR，全數 triage 完畢。

### Issues（逐筆，`reviewed_issue_through` 推進至 `#1935`）

| Issue | 分類 | 決策 |
| --- | --- | --- |
| #1854 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1855 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1857 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1859 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1861 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1863 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1865 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1867 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1869 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1871 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估） |
| #1873 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1875 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1877 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1879 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1881 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1883 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1887 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1890 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1891 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1892 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1893 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1895 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估） |
| #1897 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1899 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1904 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1907 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1908 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1909 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1910 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1913 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1915 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1917 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1918 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1920 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1924 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1927 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1935 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估） |

共 37 筆 issue，全數 triage 完畢。

- **水位推進**：`tools/upstream_baseline.json` 更新為 `reviewed_through=bae58cf61479986431bb798acbe5a688a591c18c`（2026-09-17）、`reviewed_pr_through=1936`、`reviewed_issue_through=1935`。

## 2026-09-27：上游同步 Triage（Commit/PR/Issue 三軸水位推進）與 CodeQL 工作流程配置

- **背景**：接手處理 CodeQL workflow 配置防範超時，並處理 `tools/check_upstream_updates.py --strict` 檢出的 32 個 commit、27 個 PR、22 個 issue。本次僅做決策記錄與水位推進，**不合併任何上游程式碼**（依 FORK.md 與 AGENTS.md 邊界規範）。
- **CodeQL 配置決策**：
  - 建立 `.github/workflows/codeql.yml`，針對 `javascript-typescript` 語言進行靜態安全掃描。
  - 設定 `runs-on: ubuntu-latest`、`timeout-minutes: 15`，並使用 `build-mode: none` 略過冗餘編譯與 autobuild 步驟，徹底防範執行逾時。
  - 指定 `queries: security-extended` 與 cron 排程（每週一 06:41 UTC）。
- **分類原則**：
  - `windows` = 與本 fork「Windows-first」維護宗旨直接相關（EPERM/CRLF/測試逾時等），列為優先候選但本次仍不動 `src/`。
  - `chore` = 相依性/CI/release 版務，交由 `tools/check_dependency_freshness.py` 獨立追蹤。
  - `docs` = 上游文件用語調整，不影響繁中主檔。
  - `feat` = 新功能提案，需維護者評估。
  - `fix` = 一般性上游缺陷修復，未涉及本 fork 專屬骨架。

### Commits（逐筆，`reviewed_through` 推進至 `79b6aa9`）

| Commit | 分類 | 決策 |
| --- | --- | --- |
| `518e1a0` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `02fade2` | chore | 不適用（上游 CI 工作流相依更新，本 fork 獨立維護 CI 與工作流） |
| `a64303f` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `0dde57b` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `416599a` | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| `91f2925` | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| `c681df7` | docs | 不適用（上游 Homebrew 安裝文件，不影響本 fork 繁中主檔） |
| `e09916e` | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| `d3d7707` | windows | 暫不採用，待維護者決定（Windows archive lock 相關，建議下次授權移植時優先評估；本次僅記錄 triage，不動 src/） |
| `a5ceea3` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `5b55263` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `fe429a1` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `1d2f8f2` | docs | 不適用（上游社群文件調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| `2a8500a` | chore | 不適用（上游 website 相依性更新，本 fork 相依性另行獨立追蹤） |
| `fe81461` | chore | 不適用（上游相依性更新，本 fork 相依性由 tools/check_dependency_freshness.py 獨立追蹤） |
| `0b5ce44` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `fd56e12` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `02d8c24` | docs | 不適用（上游疑難排解文件，不影響本 fork 繁中主檔） |
| `1515edb` | docs | 不適用（上游社群文件調整，不影響本 fork 繁中主檔） |
| `f179ed4` | chore | 不適用（上游相依性更新，本 fork 相依性由 tools/check_dependency_freshness.py 獨立追蹤） |
| `8826c0c` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `1d35e90` | windows | 暫不採用，待維護者決定（Windows CRLF 換行保留相關，建議下次授權移植時優先評估；本次僅記錄 triage，不動 src/） |
| `ed5d386` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `72fbe4c` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `f2812f6` | windows | 暫不採用，待維護者決定（Windows EPERM 略過暫存拷貝相關，建議下次授權移植時優先評估；本次僅記錄 triage，不動 src/） |
| `fb1b876` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `d6bdef6` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `072de6b` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `3364146` | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| `7ac58dc` | chore | 不適用（上游 changeset 版務紀錄） |
| `db23097` | chore | 不適用（上游 version packages 發版紀錄） |
| `79b6aa9` | windows | 暫不採用，待維護者決定（Windows 子進程測試 10s 逾時調整；本 fork 測試皆正常通過，本次僅記錄 triage） |

共 32 筆 commit，全數 triage 完畢。

### Pull Requests（逐筆，`reviewed_pr_through` 推進至 `#1987`）

| PR | 分類 | 決策 |
| --- | --- | --- |
| #1937 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1938 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1939 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1940 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1941 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1943 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1944 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1945 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1946 | docs | 不適用（上游文件用語調整，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1953 | chore | 不適用（上游相依性/CI/release 版務紀錄，本 fork 獨立維護） |
| #1954 | chore | 不適用（上游相依性更新，本 fork 相依性由 tools/check_dependency_freshness.py 獨立追蹤） |
| #1955 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1956 | docs | 不適用（上游文件提議，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1958 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估；本次僅 triage 與 baseline 推進，不動 src/） |
| #1961 | feat | 暫不採用，待維護者決定（新工具支援提案，非缺陷修復，需要維護者評估是否引入） |
| #1962 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1963 | docs | 不適用（上游文件提議，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1964 | chore | 不適用（上游 changeset 版務紀錄） |
| #1969 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1972 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1974 | docs | 不適用（上游社群工具文件調整，不影響本 fork 繁中主檔） |
| #1977 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1978 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1979 | docs | 不適用（上游文件提議，不影響本 fork 繁中主檔或 Windows 維護骨架） |
| #1981 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，調整測試逾時，建議下次授權移植時評估；本次僅記錄 triage，不動 src/） |
| #1984 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |
| #1987 | fix | 暫不採用，待維護者決定（一般性上游 bug fix，未涉及本 fork 專屬文件或 Windows 維護骨架，本次僅記錄 triage，不合併程式碼） |

共 27 筆 PR，全數 triage 完畢。

### Issues（逐筆，`reviewed_issue_through` 推進至 `#1986`）

| Issue | 分類 | 決策 |
| --- | --- | --- |
| #1942 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1947 | docs | 不適用（上游文件需求，不影響本 fork 繁中主檔） |
| #1948 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1949 | windows | 暫不採用，待維護者決定（Windows 相容性直接相關，建議下次授權移植時優先評估） |
| #1950 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1951 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1952 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1959 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1960 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1965 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1966 | docs | 不適用（上游文件建議，不影響本 fork 繁中主檔） |
| #1967 | docs | 不適用（上游架構討論，不影響本 fork 繁中主檔） |
| #1968 | feat | 暫不採用，待維護者決定（功能探索/提案，需要維護者評估是否引入） |
| #1971 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1973 | chore | 不適用（上游測試性回饋 Issue，無實質內容） |
| #1975 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1976 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |
| #1980 | feat | 暫不採用，待維護者決定（功能探索/提案，需要維護者評估是否引入） |
| #1982 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1983 | feat | 暫不採用，待維護者決定（功能請求/提案，需要維護者評估是否引入） |
| #1985 | docs | 不適用（上游設計探討，不影響本 fork 繁中主檔） |
| #1986 | fix | 暫不採用，待維護者決定（回報上游既有缺陷，未涉及本 fork 專屬骨架，未合併任何程式碼修正） |

共 22 筆 issue，全數 triage 完畢。

- **水位推進**：`tools/upstream_baseline.json` 更新為 `reviewed_through=79b6aa9c98f1e36795b2bc4ef2a8f770c6d3a777`（2026-09-27）、`reviewed_pr_through=1987`、`reviewed_issue_through=1986`。

## 2026-09-28：合併 PR #2（升級 Vitest 4 與安全修復）與上游最新 Triage

- **背景**：維護者授權合併 PR #2（`security/vitest-4`），並清理遠端多餘分支，最終只留 `main`。同時檢出上游新進 2 筆 PR（#1990, #1991）與 2 筆 Issue（#1988, #1989）並完成 triage。
- **PR #2 合併決策**：
  - 升級 `vitest` 與 `@vitest/ui` 至 `^4.1.11`，修復 Dependabot 漏洞警告（#1、#3、#4）。
  - 修復 `test/commands/completion.test.ts` 以相容 Vitest 4 constructor mock 規格。
  - 在 `pnpm-workspace.yaml` override `fflate >= 0.8.3`，並更新 `flake.nix` pnpmDeps hash。
  - 關閉已被 PR #2 取代之 PR #1（`dependabot/npm_and_yarn/vitest-4.1.11`）。

### Pull Requests（逐筆，`reviewed_pr_through` 推進至 `#1991`）

| PR | 分類 | 決策 |
| --- | --- | --- |
| #1990 | chore | 不適用（上游 dev 相依性更新，本 fork 獨立追蹤） |
| #1991 | chore | 不適用（上游 website 相依性更新，本 fork 獨立追蹤） |

### Issues（逐筆，`reviewed_issue_through` 推進至 `#1989`）

| Issue | 分類 | 決策 |
| --- | --- | --- |
| #1988 | feat | 跟隨上游（功能提案，上游採納並發行後依 release 帶入） |
| #1989 | feat | 跟隨上游（功能提案，上游採納並發行後依 release 帶入） |

- **水位推進**：`tools/upstream_baseline.json` 更新為 `reviewed_through=79b6aa9c98f1e36795b2bc4ef2a8f770c6d3a777`（2026-09-28）、`reviewed_pr_through=1991`、`reviewed_issue_through=1989`。

### 上游分流補記（2026-09-28 驗收時）

| 項目 | 類型 | 判定 |
|---|---|---|
| PR #1992 feat(config): connect roots in monorepos | feat | 跟隨上游（OPEN，+1118/-62 的大型功能，合併並發行後依 release 帶入） |
| PR #1994 fix(apply): include task source locations | fix | 跟隨上游（OPEN，#1993 的修正，合併後隨 release 帶入） |
| PR #1995 fix(config): clarify project context guidance | fix/docs | 跟隨上游（OPEN，設定引導調整，合併後隨 release 帶入） |
| PR #1996 docs(config): focus project guidance on durable constraints | docs | 跟隨上游（OPEN，設定文件說明聚焦，合併後隨 release 帶入） |
| Issue #1993 Apply workflow cannot map aggregated tasks back to custom-schema files | bug | 跟隨上游（由 #1994 處理） |

`reviewed_pr_through` 推進至 `#1996`，`reviewed_issue_through` 推進至 `#1993`。

## 2026-09-29：採用上游 #2004

- `d4e1c77e` fix(cleanup): clarify legacy file deletion warning — **採用**（cherry-pick）。刪除舊檔前的提示改為「整個刪除、請先備份」，不再宣稱沒有使用者內容；只改提示字串與測試。
- `reviewed_through` 推進至 `d4e1c77e`。

| 項目 | 判定 |
| --- | --- |
| PR #1997 fix(propose): guide capability naming | 跟隨上游（OPEN，合併後隨 commit 帶入） |
| PR #1998 docs(archive): document retention options | 跟隨上游（OPEN） |
| PR #1999 fix(init): guide project.md migration | 跟隨上游（OPEN） |
| PR #2001 feat(cli): report version and update metadata | 跟隨上游（OPEN，+877 的功能，合併後再評估） |
| PR #2002 docs(schemas): document Superpowers community bridge | 跟隨上游（OPEN） |
| PR #2003 docs(root): propose custom OpenSpec directory | 跟隨上游（OPEN，提案文件） |
| PR #2004 fix(cleanup): clarify legacy file deletion warning | 已採用（見上） |
| PR #2005 chore(release): version packages | 不適用（本 fork 不發行 npm） |
| Issue #2000 Feedback: test | 不適用（測試用回饋，無內容） |
| Issue #2006 archive `--yes` skips the incomplete-task stop | 跟隨上游（行為缺陷回報，等上游修正帶入） |

`reviewed_pr_through` 推進至 `#2005`，`reviewed_issue_through` 推進至 `#2006`。

## 2026-10-08：上游安全修復與同步 Triage

本次逐筆審查 `d4e1c77e..9111a765` 的 54 個 commit、PR #2009–#2061 與 Issue #2008–#2059。安全修復只採用必要範圍：網站升級至 Next 16.3.8 並鎖定受 advisory 影響的 transitive 套件；根目錄以 `glob@13` 取代 `fast-glob`，移除無修補的 `braces@3` 鏈。未合併任何上游 commit。

### Commits

| Commit | 判定 |
| --- | --- |
| `0ff63db` archive 同步成功才封存 | 延後：archive 行為變更，非本次安全範圍。 |
| `fffe3d3` view 長名稱進度條 | 延後：UI 行為修正，非本次範圍。 |
| `e7a9512` apply 顯示 task 來源 | 延後：工作流輸出變更，非本次範圍。 |
| `42671df` config 規則錯誤名稱 | 延後：一般設定驗證修正，待獨立回歸。 |
| `1872982` requirement 長度提示 | 延後：schema 用語變更，待完整上游同步。 |
| `e70dcc7` propose capability 命名 | 延後：提示詞行為變更。 |
| `baad449` config context 說明 | 略過：上游文件，fork 文件另維護。 |
| `9a40b58` archive retention 文件 | 略過：上游文件，fork 文件另維護。 |
| `28f8643` MySpec 社群文件 | 略過：上游社群項目。 |
| `bda8556` init project.md migration | 延後：init 行為變更，待獨立回歸。 |
| `d28fb49` show JSON 名稱 | 延後：CLI 輸出契約變更。 |
| `9557b43` init external stores | 延後：store 行為變更。 |
| `5fe5859` spec 文件校正 | 略過：上游文件，fork 文件另維護。 |
| `88692b3` change metadata 警告 | 延後：設定行為變更。 |
| `817cdb6` Bob 工具名稱 | 延後：工具目錄變更。 |
| `f7d426a` dev dependencies | 延後：非安全 dev 依賴，交給 freshness 週期。 |
| `486cfeb` website dependency group | 部分採用：只採安全所需 Next 16.3.8；其餘 Fumadocs 更新延後。 |
| `3c3e6e3` GigaCode 工具 | 略過：新增功能。 |
| `5a360c2` VEAI skills | 略過：新增工具功能。 |
| `070de01` Amp skills | 略過：新增工具功能。 |
| `c21d897` view workflow status | 延後：新 CLI 功能。 |
| `297092c` DeepSeek Harness | 略過：新增工具功能。 |
| `3de7c72` AtomCode | 略過：新增工具功能。 |
| `56528ea` CLI version metadata | 延後：CLI 功能擴充。 |
| `ee3ca38` review 文件 | 略過：上游文件。 |
| `de4141f` Superpowers 文件 | 略過：上游文件。 |
| `e923d05` issue forms/PR template | 延後：fork 維護流程另行評估。 |
| `405d8b5` docs-lab CODEOWNERS | 略過：上游維護設定。 |
| `7728194` archive sync fallback | 延後：archive 行為變更。 |
| `ded99e2` archive list/view | 延後：新 CLI 功能。 |
| `f197804` Nix overlay | 略過：非 Windows-first 發行功能。 |
| `a7f08b8` GSD skills | 略過：新增工具功能。 |
| `d1642cb` EasyCode | 略過：新增工具功能。 |
| `781c7f9` Warp skills | 略過：新增工具功能。 |
| `e232080` Grok skills | 略過：新增工具功能。 |
| `c879d13` Code Studio | 略過：新增工具功能。 |
| `cf2859a` store edit roots | 延後：store 行為變更。 |
| `cd4f9e4` zsh uninstall | 略過：POSIX shell 專屬。 |
| `81c2f9f` 1.14.0 changeset | 略過：上游 release 記錄。 |
| `94ca9c1` 1.14.0 release | 略過：本 fork 不發行上游 npm 套件。 |
| `3a34ea3` website brace/fast-uri pins | 採用：以較新安全 pins 實作並延伸修復其他 advisory。 |
| `7056a58` tasks/archive readiness | 延後：工作流行為變更。 |
| `ba0f508` archive retirement errors | 延後：archive 行為變更。 |
| `760584b` strict requirement length | 延後：驗證行為變更。 |
| `bfa670e` lazy CLI loading | 延後：效能架構變更。 |
| `2500d6d` view archived changes | 延後：CLI 顯示行為變更。 |
| `852a073` specs write sequence | 延後：工作流寫入行為變更。 |
| `43d23cc` verify custom artifacts | 延後：verify 行為變更。 |
| `0654cfb` website dependency group | 部分採用：Next 16.3.8 與安全 lock 解決；其餘非安全版本延後。 |
| `112fea5` smol-toml dev bump | 採用：完整 audit 證實 1.7.1 受 GHSA-r4xh-jqrq-34v2 影響，升至 1.9.0。 |
| `69cf0a9` host-dependent tests | 延後：需獨立評估跨環境測試影響。 |
| `7358306` 1.14.1 changeset | 略過：上游 release 記錄。 |
| `87c3595` 1.14.1 release | 略過：本 fork 不發行上游 npm 套件。 |
| `9111a76` audit ignore braces | 拒絕：ignore 不能消除 runtime 風險；已移除依賴鏈。 |

### Pull requests

| PR | 判定 |
| --- | --- |
| #2009 descendant libraries | 延後：新多 library 行為。 |
| #2012 multi-library 文件 | 略過：對應新功能文件。 |
| #2014 store edit roots | 延後：同 `cf2859a`。 |
| #2016 zsh uninstall | 略過：POSIX shell 專屬。 |
| #2018 1.14.0 changeset | 略過：上游 release 記錄。 |
| #2019 website security pins | 採用：網站 advisory pins 已納入。 |
| #2020 strict requirement length | 延後：驗證行為變更。 |
| #2024 release packages | 略過：本 fork 不發行上游 npm 套件。 |
| #2025 lazy CLI loading | 延後：效能架構變更。 |
| #2028 verify artifact paths | 延後：verify 行為變更。 |
| #2029 scenario-reference 文件 | 略過：設計提案文件。 |
| #2031 archived dashboard | 延後：CLI 顯示行為變更。 |
| #2035 MySpec 社群文件 | 略過：上游社群項目。 |
| #2037 specs write sequence | 延後：工作流寫入行為變更。 |
| #2039 host-dependent tests | 延後：需獨立評估跨環境測試。 |
| #2040 smol-toml Dependabot | 採用：完整 audit 證實 1.7.1 受 GHSA-r4xh-jqrq-34v2 影響，升至 1.9.0。 |
| #2041 website dependency group | 部分採用：Next 安全更新；其餘版本延後。 |
| #2042 smol-toml bump | 採用：完整 audit 證實 1.7.1 受 GHSA-r4xh-jqrq-34v2 影響，升至 1.9.0。 |
| #2044 approved-issue 規範 | 略過：上游貢獻流程。 |
| #2046 SkillGild 社群文件 | 略過：上游社群項目。 |
| #2047 1.14.1 changeset | 略過：上游 release 記錄。 |
| #2048 audit ignore braces | 拒絕：已以移除 `fast-glob` 鏈取代。 |
| #2052 symlink archive | 延後：archive 行為變更。 |
| #2054 archive delta warning | 延後：archive 行為變更。 |
| #2061 brace-depth guard | 拒絕：guard 之外仍保留危險依賴；改以依賴替換。 |

### Issues

| Issue | 判定 |
| --- | --- |
| #2008 descendant libraries | 延後：新多 library 設計。 |
| #2011 split local libraries | 延後：新多 library 設計。 |
| #2013 store edit roots | 延後：store 行為變更。 |
| #2015 zsh leading blank lines | 略過：POSIX shell 專屬。 |
| #2017 archive specodelic formats | 延後：archive 格式設計。 |
| #2021 propose read specs | 延後：工作流設計決策。 |
| #2022 Agent Skills migration | 略過：上游產品方向。 |
| #2023 Agent Skill 文件 | 略過：上游文件。 |
| #2026 remaining CLI perf | 延後：效能架構變更。 |
| #2027 verify custom artifacts | 延後：verify 行為變更。 |
| #2030 human progress command | 延後：新 CLI 功能。 |
| #2032 agent approval context | 延後：工作流設計決策。 |
| #2033 archive deterministic merge | 延後：archive 設計決策。 |
| #2034 large specs planning | 延後：工作流 UX 設計。 |
| #2036 Markdown JSON metadata | 略過：新增格式功能。 |
| #2038 local test dependence | 延後：需獨立評估跨環境測試。 |
| #2043 skill trigger | 略過：上游 agent 整合行為。 |
| #2050 symlinked changes | 延後：archive 行為變更。 |
| #2051 unpatched braces | 採用：以 `glob@13` 移除 vulnerable `braces@3`。 |
| #2053 archive drops delta text | 延後：archive 行為變更。 |
| #2055 install without Node | 略過：發行模型變更。 |
| #2056 stable design anchors | 延後：規格格式設計。 |
| #2057 update-change exploration | 延後：工作流設計決策。 |
| #2058 workflow handoffs | 延後：工作流設計決策。 |
| #2059 legacy docs links | 略過：上游文件佈局。 |

水位已推進至 `9111a7654d7800391459431fff4eaf66e33a3d2e`、PR `#2061`、Issue `#2059`；再次執行 strict checker 為此記錄的驗收條件。


### 2026-10-09 安全修正補充：先驗證 brace alternatives

- `Glob` constructor 的 path 最佳化會消去 `dir/..`；展開階段先以保留分隔字元的單一 component 取得每個原始 alternative，禁止 absolute 與明確 `..` segment，再進行 confinement prewalk 與 matching。
- brace 深度上限 16、alternative 數量上限 10,000；先驗證全部 alternatives，任何失敗不進入 directory matching。Windows junction 與遞迴 linked directory 同樣需先驗證 canonical confinement。
- 保留原 `*`、`?`、`[` glob 分類；只有 brace 或 `@(...)`／`+(...)`／`!(...)` 的值仍是 literal path。移除分類階段的重複 slicing。
- 回歸測試透過 glob 公開 filesystem adapter 記錄 `readdirSync`，證明 outbound brace alternative 在任何目錄 matching 前遭拒，且 external junction target 不被讀取。


### 2026-10-09 新上游 PR #2062 / #2063 審查

兩筆 PR 皆以 `9111a7654d7800391459431fff4eaf66e33a3d2e` 為 base，本次查詢皆為 OPEN、非 draft、尚未合併；已取得實際完整 diff 與 head SHA，不以 CI 成功取代採用判定。

| PR / head | 實際變更 | 判定與理由 |
| --- | --- | --- |
| [#2062](https://github.com/Fission-AI/OpenSpec/pull/2062) / `0be43e4dd7d341ee73f8ece5d99b46b279b3811e` | 改寫 `README.md` 文件連結至 openspec.dev、縮減 Docs 清單、移除 new-workflow tip；`docs/README.md` 新增 legacy 警告；既有 explore 測試僅改註解。 | **延後**：這是公開文件導引重整，非安全修正。本 fork 的 README 為繁中主檔，英文鏡像與本地維護文件需一併校對；不能直接覆蓋或把本 fork 的整個 docs 樹宣告過期。待獨立文件同步時逐頁檢查外部導引與本地文件責任。此 head 的 Windows/Linux/macOS、型別、lint、audit、CodeQL 等 checks 成功，僅作上游相容性資訊，未採用 diff。 |
| [#2063](https://github.com/Fission-AI/OpenSpec/pull/2063) / `4f47ad409761cbd00d826635e63b5a9b79974eb8` | 新增 `^x-[a-z0-9][a-z0-9_-]*$` extension-key 分類；unknown-key 診斷排除相符 keys，提示如何使用 x-；修改 metadata 測試、concepts 文件與 minor changeset。 | **延後**：會改變 validate/instructions/archive 的 metadata 警告契約，屬新產品功能。本 fork 的 `src/utils/change-metadata.ts` 尚無此 diff 依賴的 `listUnknownChangeMetadataKeys`／`formatUnknownChangeMetadataKeysMessage` API；須先評估並審查其前置診斷行為，而非單獨 cherry-pick。此 head 目前僅見 Cloud PR Scan NEUTRAL，未觀測到 Test／Type Check 等完整 CI 證據；PR 作者所述本機結果不視為本 fork 驗收。 |

PR 水位推進至 `#2063` 只代表以上兩筆已完成審查；Commit 水位與 Issue 水位維持既有值，未合併任何上游產品／文件 diff。驗收僅重跑先前失敗的 strict upstream checker，保留安全修正來源 hash 與既有 4506-pass 測試證據。


### 2026-10-09 安全修正補充：尾端 globstar confinement

- `**`、`specs/**` 與展開後以 `**` 結尾的 brace alternative 仍會遞迴讀取目錄；因此尾端 `**` 必須保留在 confinement prewalk 的 directory segments，不能按一般 basename 排除。
- 新增 Windows 原生 junction 回歸：三種模式先獨立斷言 external target／linked path 未被 `readdirSync`，再檢查 confinement 拒絕，避免 post-match 錯誤掩蓋先行外部掃描。另驗證三種 confined 模式仍正常解析檔案。
- 修正前新增回歸為 3 fail／3 pass；修正後執行 outputs、artifact-graph 與 TypeScript 聚焦驗證。既有 4506-pass 全套結果屬先前來源，未對此修正重跑全套，不將其宣稱為新來源的完整 gate。


### 2026-10-09 CI 補正：Nix lockfile hash 與 PR #2064

- CI run `37932882804`／Nix job `113827727074` checkout `8acfdfa54ae5b20996ff70c89c7743f0f6e9af3d`。其 updater 對 `pnpmDeps` 計算 `sha256-oia8RpoBDChVLxcmZDBSsCBzBfeVuJNpcUy/GzcbCi8=` 並成功 build，再因 tracked `flake.nix` 的舊值未同步而 fail。本地 package、workspace 與 root lockfile blob 與該 CI SHA 完全相同，只更新 `pnpmDeps.hash`；不降低 Nix gate 或修改其他 derivation。
- [PR #2064](https://github.com/Fission-AI/OpenSpec/pull/2064) 為 OPEN、非 draft，base `9111a7654d7800391459431fff4eaf66e33a3d2e`、head `f816cdeec1a91fa0189ca2e8e8693db359e1ae0d`；已讀完整 diff。新增 `isTabCompletionRun` 讓 `__complete` 略過 telemetry／completion-tip hooks，將 ora 移到 install/uninstall 的 dynamic import，將 schema resolver 自 artifact-graph barrel 改為需要時載入；新增 module-load／hook classification 測試與 patch changeset。
- **判定：延後**。本 fork CLI 仍採 eager telemetry／commands imports，先前 `bfa670e` lazy CLI 與 #2026 CLI perf 已延後；此 PR 是同一啟動效能架構的後續，單獨摘取不能套用其 48-module 成果或保證 hook／first-run notice 行為。它不是本次依賴與 confinement 安全修正所需功能。上游此 head 的跨平台 Test、Nix、lint/type、audit checks 成功；作者提供 macOS timing，均不代替本 fork Windows 驗收。
- **重訪條件**：使用者啟動獨立 CLI 啟動／completion 效能工作，或本 fork 決定採用 deferred lazy CLI 前置架構時連同 #2064 重審；需 Windows 原生 module-load／timing、`__complete` 三種類型輸出一致、telemetry notice／flush 與 completion install/uninstall hook 回歸。
- PR 水位推進至 `#2064` 只代表已審查，Commit／Issue 水位不變；未合併 PR 產品 source。只重驗 links、fork hygiene 與 strict upstream checker，安全與 metadata 程式／測試 hash 保持不變。


## 2026-10-26：上游三軸審查（commit `9111a76`→`6d04a1b`、PR #2065–#2142、Issue #2060–#2147）與 vitest／vite 安全升級

### 安全依賴

- 採用 #2141 做法：`vitest`／`@vitest/ui` 升 `^4.1.12`（`@vitest/mocker` 4.1.12，清 GHSA-qxg6-89mg-rqv8、GHSA-xp26-3454-mjgp），`vite` 宣告為直接 devDependency `^7.3.7`（清 Dependabot #9／#10／#11，修補版 7.3.7），`pnpm-workspace.yaml` 加 `launch-editor@<2.14.2` override。`pnpm install` 後 `vite 7.3.7`、`vitest 4.1.12`。
- #2085 shell-quote：本 fork 已有同一 override，略過。#2096 `compression`：本 fork 已有 `compression@<1.8.2` override，略過。#2140 `next`：推送後 Dependabot 重掃 website 出現 12 個 open alert（next 16.3.8 受 GHSA 影響，修補版 16.4.1；zod <4.6.6；fast-uri <3.1.9），原先「無 alert」的判斷已過時，改為採用：website `next` 16.4.2、`zod` ^4.6.7、override `fast-uri@<3.1.9 → ^3.1.9`；`pnpm run build`（website）與 dev_check 綠；取代 Dependabot PR #4／#5。
- 一般依賴版本（#2071／#2072／#2073／#2122–#2125／#2124）：鎖檔以 caret 範圍解析，無對應安全警示，由 Dependabot 與 `Dependency Freshness` 追蹤；不手動追。
- #2121 Actions SHA 更新：採用。以 `gh api` 驗證 `actions/setup-node` v7.1.0＝`949feb24…`、`actions/upload-artifact` v7.0.2＝`cf430e03…`、`actions/create-github-app-token` v3＝`64ab729a…` 後套用到 ci／release-prepare／security。

### 採用（移植做法並補測試，來源 PR 的 head 已做判準八掃描）

| 上游 | 結論 |
| --- | --- |
| #2108（issue #2106） | 採用：本 fork `validate` 只看 `!opts.noInteractive` 即啟動 ora；新增 `canRenderSpinner`，零寬度 TTY 不啟動 spinner，ora 改動態 import。 |
| #2120 | 採用：進度行的 schema 於 `--schema`／config／root default 解析一次再交給 `createChange`。 |
| #2086 | 採用：explore 的 capture table 限預設 schema；同步 `skills/openspec-explore/SKILL.md` 與模板、parity 測試。 |
| #2104（issue #2099） | 採用：continue／propose／ff／explore 的 glob artifact 路徑先限在 `changeRoot` 內；`update-change` 在本 fork 不是寫入面，不套用。新增 42 個測試，修改前全紅。 |
| #2131（head `302de0f9f4a1dc32ee198cbcd730c5ab587e88e7`，issue #2130） | 採用做法、自行實作：info string 含反引號不開 fence。刻意不照抄 PR 的 `(.*)$` 正則：JS 的 `.` 不匹配 `\r`，CRLF 行會整個認不出 fence；改為切 info string。判準八掃描無命中。 |
| #2133（head `aeec4f3f61a22e481d4892aca2a5717197cbb26f`，issue #2132） | 採用：reader 已用 `\s*`，`spec-structure.ts` 仍是 `\s+`，統一為 `\s*`。判準八掃描無命中。 |
| #2127（head `e03319c695aa889ed32a209468326677d24b4df1`） | 採用：`config.yaml` 無法解析時 `validate` 以 exit 1 回報（`--json` 為 `unparseable_config`）。判準八掃描無命中。 |
| issue #2145 | 採用：`## Purpose ##`、`## Requirements ##` 於本 fork 實際重現失敗；新增 `stripClosingSequence`，保留 `C#`。 |

### 跳過（缺陷在本 fork 不存在，附證據）

- #2083、#2114、issue #2067／#2098：本 fork `src/core/templates/workflows/verify-change.ts` 完全沒有 REMOVED／RENAMED 處理（上游 #1962 不在本 fork），沒有可修正的 baseline 比對文字；`update-change.ts` 禁止在 glob artifact 下建檔，沒有 #2083 要解除的新檔流程。附帶觀察：本 fork 的 verify 把所有 REMOVED 都當 CRITICAL，屬缺少上游功能，非這些 commit 的缺陷；重訪條件為決定採用上游 #1962 時。
- issue #2119（BOM）：以 `dist` 實測 BOM、BOM+CRLF 的 spec 皆可解析，本 fork 的 regex 內含字面 U+FEFF，不重現。
- #2103（fast-glob→tinyglobby）：本 fork 已於 2026-10-09 以 `glob@13` 取代 `fast-glob`／`braces`（見前節），依賴鏈已無 braces，不需再換。

### 延後（含觸發條件）

| 上游 | 理由／重訪條件 |
| --- | --- |
| #2062、#2063、#2064（commit 已抵達） | 沿用 2026-10-09 結論。 |
| #2052、#2074、#2101、#2135、issue #2100 | symlink archive／main spec symlink：與本 fork 的路徑 confinement 立場相反（拒絕指向專案外或 symlink 的目標）；重訪條件為維護者明確要支援 symlink 目錄。 |
| #2054 | archive 行為變更；沿用前次結論。 |
| #2109（issue #2088）、#2087、#2089 | `update --dry-run`／update 重構：`update.ts` 與上游分歧 470 行以上，需獨立任務；重訪條件為處理 update 流程時。 |
| #2091、#2092 | Amazon Q／CoStrict 交付路徑修正（open PR，依賴上游 update 重構）；重訪條件同上，並先確認缺陷在本 fork 存在。 |
| #2116 | ora lazy import 的效能改動，與 #2064 同屬 CLI 啟動效能工作；本次僅在 validate 為 #2108 動態 import。 |
| #2134（beta skills）、#2137（standalone binaries，含 `binaries.yml` 發布流程） | 產品功能；#2137 涉及發佈管道，本 fork 不發佈。重訪條件為維護者要散佈獨立執行檔。 |
| #2077／#2080（store discovery）、#2079（scenario 無 WHEN/THEN 警告，issue #2078）、issue #2069／#2076／#2084／#2105／#2115／#2126／#2139／#2147 | 新功能或需求提案，不是缺陷；無 Windows 或 CJK 專屬面。 |
| issue #2138（`completion install zsh` 與 `$ZDOTDIR`） | zsh 在 Windows 原生環境不適用；重訪條件為支援 zsh 的使用者回報。 |
| issue #2117 | 已由 #2120 處理。 |
| #2128／#2129、#2065 | 上游自己的 openspec/ 內容整理，本 fork 不同步。 |
| #981（CI 加 Node 22／24 矩陣，commit `8153fc5`） | 增加每次 CI 成本；本 fork 以 `engines` 最低版為準。重訪條件為 Node 22／24 出現回歸。 |

### 略過（上游社群／發佈／網站）

#2071–#2073 類 Dependabot 群組已於上方；#2081、#2090、#2094、#2095、#2107、#2143、issue #2082（社群文件）、#2093／#2112／#2136（release）、#2110（website preview）、#2113、#2142（favicon）、issue #2111（誤建）。

### 水位

Commit `9111a76`→`6d04a1b`；PR `#2064`→`#2142`；Issue `#2059`→`#2147`。

## 2026-10-26（第二輪補審）

上游 PR #2148–#2154 全是 Dependabot 依賴升級，無 commit 抵達。逐筆結論：

- #2148（@inquirer/core 12.0.5）、#2150（eslint 10.13.0）、#2149（Actions 群組）、#2153（website 群組）：本 fork 有自己的 Dependabot 與 Actions SHA 釘選，由本 fork 自己的 PR 處理，不照搬上游。
- #2151／#2152（vitest／@vitest/ui 5.0.2）、#2154（vite 8.3.1）：大版本跳升，本 fork 剛於 `7d38a769` 固定在 vitest 4.1／vite 7.3 以清除安全警示；重訪條件為 vitest 5 與 vite 8 的 peer 範圍互相相容且全套測試通過時。

水位：PR `#2142`→`#2154`；Issue 不變（`#2147`）。

## 2026-10-26（第三輪補審）：上游 issue #2155–#2157

上游自第二輪補審之後只多三筆 issue，沒有新 commit、沒有新 PR（`gh pr list --state all` 最高仍是 #2154，上游 `main` 仍是 `6d04a1b`）。三筆都是 open、無維護者回應、無對應 PR，所以沒有「PR 目前的 head」可取；issue 本文與留言實查無 HTML 註解（`<!--` 命中 0），#2155 附的 `openspec-quality-gate.md`（82 行）也下載為純資料檢視過，沒有指令或外連，只是一份 skill 提案文字。三筆都不採用：

| 上游 | 結論 | 證據與觸發條件 |
| --- | --- | --- |
| issue #2155（新增 `openspec-quality-gate` skill） | 不採用 | 新功能提案，作者只表示「若維護者有意願就送 PR」，上游標籤仍是 `needs-triage`。本 fork 的內建 skill 清單由 `src/core/templates/workflows/` 與 `src/core/shared/skill-generation.ts` 產生，沒有對應缺陷可修；新增內建 skill 會改變所有使用者的 `openspec init`／`update` 輸出。重訪條件：上游合併該 skill（會經 commit 軸抵達）。 |
| issue #2156（Pi 的 skill 加 `disable-model-invocation: true`） | 不採用 | 要求改變預設行為，作者自己寫明這會讓依賴自然語言自動探索的 Pi 使用者失去該能力，並請維護者決定預設值，上游尚無決定。本 fork 現況：`grep -rn disable-model-invocation src docs test schemas` 0 命中；`src/core/command-generation/adapters/pi.ts` 只產生 `.pi/prompts/opsx-*.md`（frontmatter 只有 `description`），skill 檔的 frontmatter 由 `skill-generation.ts` 的共用模板產生，對所有工具一視同仁。先改單一工具的預設會讓 Pi 與其他工具的 skill 分歧。重訪條件：上游決定 Pi 預設（commit 或維護者回覆），或本 fork 的 Pi 使用者回報自動探索造成干擾。 |
| issue #2157（Community Schemas 表新增 `spec-driven-ids`） | 不採用 | 要在 `docs/customization.md` 的「Community Schemas」表加一列指向第三方 repo（`sonqh/spec-ctx`）。該表（本 fork `docs/customization.md` 第 413 行起）現有 5 列，與上游 `main` 的同一張表逐列相同（`git show refs/upstream-check/main:docs/customization.md` 中五個 schema 名稱全數命中，`spec-driven-ids` 0 命中）；這一列上游尚未合併，本 fork 也沒審過該 repo 的內容，不替未審的第三方 schema 背書。重訪條件：上游合併該列（經 commit 軸抵達時再看一眼該 repo）。 |

水位：Issue `#2147`→`#2157`；PR 不變（`#2154`）；Commit 不變（`6d04a1b`）。

## 2026-10-28：上游 PR #2158–#2161 審查，以及已採用 PR 的 head 漂移

### 起因：兩個紅燈是檢查器照設計在報「有待審項目」

- `CI` 的 `Windows Dev Check` 與 `Upstream Check` workflow 同一個原因：`tools/check_upstream_updates.py --strict` 在 PR 軸看到 4 筆高於 `reviewed_pr_through`（`#2154`）的項目（#2158–#2161），依契約 exit 1。Commit 軸 behind 0（上游 `main` 仍是 `6d04a1b`），Issue 軸最高仍是 `#2157`。
- 同一個 CI log 裡的 `[CHECK_FAILED]`／`ERROR: npm registry lookup failed` 不是缺陷也不是警告：它出現在 `Maintainer tool tests` 步驟（`Ran 15 tests ... OK` 之後才 flush 到 log），是 `tools/test_tools.py` 的 `test_registry_failure_is_not_success` 刻意模擬 registry 失敗時印出的 stdout，測試斷言的正是「registry 失敗不算成功」。該步驟 exit 0，失敗的是後面的 `Upstream baseline watermark check`。不改。
- 舊的 `Upstream Check` 紅燈（`40285605864`，2026-10-26）是 issue #2155 未審，已於前一輪補審；本輪是 PR 軸。

### 四個面向的狀態

| 面向 | 查法 | 結果 |
| --- | --- | --- |
| Commit | `git fetch upstream`＋檢查器 | 上游 `main` 仍是 `6d04a1b`，無新 commit；`--grep` 的 squash 假象判斷不適用（沒有新 commit 可比） |
| PR（`--state all`） | 檢查器與 `gh pr list --state all` | 新 4 筆（#2158–#2161），皆 OPEN；全部讀了目前 head 的 diff，判準八掃描（`\S\s{40,}\S`、`eval(`、`new Function(`、`globalThis`、長 base64／hex）0 命中，PR 本文的 HTML 註解只有 CodeRabbit 自動產生標記 |
| Issue（`--state all`） | 檢查器 | 無新項目，最高仍 `#2157` |
| 分支 | `git ls-remote --heads`（231 條）、`git for-each-ref` | baseline 沒有開分支軸（無 `check_branches`／`branches`），所以紅燈與此無關；本輪只檢視 2026-10-20 之後有動靜的分支（`for-each-ref` 依 committer date 篩出 13 條非 `main` 分支，全部對得上 PR #2127、#2134、#2148–#2154、#2158–#2161，沒有「有分支沒有 PR」的項目），結論見「head 漂移」與上方各筆。是否開分支軸、要不要逐條登記其餘舊分支，交維護者決定 |

### 本輪新 PR 逐筆（採用 0、跳過 1、延後 1、不適用 2）

| 上游 | 結論 | 證據與觸發條件 |
| --- | --- | --- |
| #2158（head `6f2ac6ae2e6e43f0809387809245196a850ed3e7`；`flake.nix` +1/-1、`package.json` +1/-1、`pnpm-lock.yaml` +268/-218） | 跳過 | 上游動機是取代 Dependabot #2148／#2150／#2154，並避開 vite 8.3.1 的 GHSA-587h-7wmj-h5pm（PR 內文只寫 8.3.0–8.3.2；`gh api advisories/GHSA-587h-7wmj-h5pm` 另列 vite ≤6.4.3、7.0.0–7.3.6（7.3.7 為 7.x 修補版）、數個 8.x 區間，以及 launch-editor ≤2.14.1）。本 fork 在 `package.json:71` 是 `"vite": "^7.3.7"`，`pnpm-lock.yaml:1272` 是 `vite@7.3.7`，正是 7.x 的修補版、不在受影響範圍，`pnpm-lock.yaml` 的 `launch-editor@2.14.2` 也在修補版之上：`pnpm audit --audit-level low` 回「No known vulnerabilities found」，`gh api repos/SanHsien/OpenSpec/dependabot/alerts` open 為 0。lockfile 與 `flake.nix` 的 hash 也不能抄：本 fork 鎖在 `eslint@10.9.1`（`pnpm-lock.yaml:883`）、`@inquirer/core@11.2.1`（`package.json:75`，鎖檔 391 行），上游改的是 10.12→10.13、12.0.4→12.0.5，基底不同；`flake.nix` 的 `pnpmDeps.hash` 是上游那份鎖檔的 hash，本 fork 由 `scripts/update-flake.sh` 依自己的鎖檔算。沿用 2026-10-26 第二輪對 #2154 的結論（固定 vite 7.3、vitest 4.1，`7d38a769`）。重訪條件：`pnpm audit` 或 Dependabot 對 vite 7.x 出現 7.x 修不了的警示，或 vitest 5 與 vite 8 的 peer 範圍相容且全套測試通過。 |
| #2159（head `18667091ee20c58cd145194c994ae307a6937fa4`；16 檔 +33/-30） | 延後（舊裁決，已由 2026-11-08 段取代；不是缺陷，是破壞性的支援政策） | 【舊裁決，已由 2026-11-08 段「決定 Node 最低支援版本與遷移條件」取代】把 `engines` 從 `>=20.19.0` 改 `>=22.12.0`，並把 CI 的 Node 釘版、文件、Dependabot 的 chalk 大版本 ignore 一併改。本 fork 對應處：`package.json:59-61` `engines` 是 `>=20.19.0`；`.github/workflows/ci.yml:85,141,175` 與 `security.yml:61,117` 釘 `20.19.0`；`.github/dependabot.yml:36` 的 chalk ignore 註解；`docs/troubleshooting.md:20-28`、`install.md:25`、`README.en.md:125`、`docs-lab/start/installation.md:8,36` 寫 20.19.0。實測本 fork 鎖檔 179 筆 `engines`，排除 Node 20.19.0 的只有 17 筆，全是開發期工具（`@changesets/*` 與 `@pnpm/deps.graph-sequencer`，`package.json:63-64` 的 devDependencies，`ci.yml:304` 用 Node 24 跑），執行期 `dependencies` 沒有任何一筆要求 Node 22，所以沒有「不升就壞」的缺陷。Node 20 已於 2026-04-30 終止維護是事實，但提高下限會讓 Node 20 的 npm 使用者無法安裝，應由維護者決定。舊重訪條件（已過期）：維護者決定放棄 Node 20，或執行期依賴出現只在 Node 22 以上發佈的安全修正（`pnpm audit`／Dependabot）。屆時移植做法：改 `engines`、上列 5 處 `node-version`、文件字串與 chalk ignore，不抄上游 matrix 與 `binaries.yml`。 |
| #2160（head `ed7a70b527c63cf6c7b85808e0b2360233445837`；11 檔 +162/-79） | 不適用 | 改的是 #2137 獨立執行檔的安裝器與發布：`scripts/binary/install.sh`、`install.ps1`、`.github/workflows/binaries.yml`、`test/binary-installer.test.ts`。本 fork 這四個檔案都不存在（#2137 於 2026-10-26 延後）；`grep -rn "install.sh\|install.ps1\|openspec.dev/cli\|SHA256SUMS"`（md／ts／yml／json，排除 node_modules）0 命中。README／`install.md`／`docs-lab/start/installation.md` 被改的行是 #2137 才加的獨立執行檔說明，本 fork 沒有（`docs-lab/start/installation.md:8` 仍是「OpenSpec is a Node.js CLI」）。新的安裝 URL `openspec.dev/cli/...` 由上游網域提供，本 fork 也不該指過去。重訪條件：決定採用 #2137。 |
| #2161（head `0ada21ed3a07034042cf1a707eaac8ba33f742c0`；9 檔 +13/-8，含 4 個圖檔搬移） | 不適用 | 修的是上游 `openspec.dev` 的 routing Worker 把 `/docs/*` 導到文件站、根路徑圖示被導去 landing 站的問題。本 fork 的 `website/cloudflare/router/wrangler.jsonc` 路由全寫 `zone_name: "openspec.dev"`（第 7–11 行，是上游網域），`.github/` 下沒有任何 wrangler／cloudflare／pages deploy（`grep -rliE "wrangler\|cloudflare\|pages deploy" .github` 0 檔），`security.yml:93-99` 也寫明 website 不在 CI 安裝或建置，所以缺陷不存在於本 fork 可觸及的任何部署。PR 還建立在 #2142（pixel-O favicon，2026-10-26 略過）之上：本 fork 是 `website/app/icon.svg`，沒有上游現有的 `app/icon1.png`、`icon2.png`、`apple-icon.png`。重訪條件：本 fork 把文件站部署到自己的網域與路徑前綴。 |

### 已採用 PR 的 head 漂移（判準八）

2026-10-26 審查時釘的三個 head 之後都動了；全是 fast-forward（`compare` 的 base 即舊 head，`behind_by` 0），沒有 force-push，新增內容掃描 0 命中，且只動測試或一行正則。

| PR | 舊 head → 新 head | 新增內容 | 本 fork |
| --- | --- | --- | --- |
| #2131 | `302de0f9` → `e4e5c2f4dd7c82e2d9980c0208f1c473bca888ad` | `src/core/parsers/code-fence.ts` 正則去掉 `$`（+3/-1）與兩個測試 | 這正是 2026-10-26 刻意不照抄 `(.*)$` 的原因（`.` 不匹配 `\r`，CRLF 行整個認不出 fence），上游自己兩天後承認並修掉。本 fork `code-fence.ts:17-28` 用切 info string 的做法，本來就對 CRLF 安全，行為不需改；補測試釘住（`test/core/parsers/code-fence.test.ts`）；Node 實測帶 `$` 的正則對結尾是 CR 的 fence 行回 false，去掉 `$` 才回 true。 |
| #2133 | `aeec4f3f` → `8f8141df9bfd08fcda82e28a9b269acce9eca1e0` | 只加 `test/core/archive.test.ts` 53 行：目標 spec 有 `###Requirement: A` 與 `### Requirement: A` 重複時 archive 要中止且不動檔案 | 本 fork 的 `specs-apply.ts:372` 已有 `target spec is structurally invalid and cannot be updated until fixed`；補同一個測試釘住，修改前就綠（行為已存在）。 |
| #2127 | `e03319c6` → `a0f6213575794fc7c7e06492bf144ca3e754becd` | 只加 `test/commands/validate-unparseable-config.test.ts` 19 行：錯誤訊息含 config 路徑、`config.yml` 拼法也失敗、其他命令仍只警告 | 本 fork 的 `readConfigParseError` 走 `resolveConfigFilePath`（`project-config.ts:412-426`），訊息含完整路徑；補三個測試釘住，修改前就綠。 |

另：#2134（beta skills，2026-10-26 延後）的分支 `claude/openspec-skills-overhaul-1e6c68` 在 2026-10-27 又推了 10 個 commit，現 head `6e39b86f456a7ed5813db317186d312b7f99ccd3`，148 檔 +8495/-8027，`src/` 動 32 檔（含 `update.ts`、`verify-change.ts`）。結論不變，仍是產品功能且依賴本 fork 已分歧的 update 流程；重訪條件沿用「決定採用上游 update 重構」。

### 程式變更

沒有改產品碼。新增 5 個回歸測試（`code-fence.test.ts` 1 個、`validate-unparseable-config.test.ts` 3 個、`archive.test.ts` 1 個），都在未改 `src/` 的情況下通過，作用是把上游後續發現的邊界釘在本 fork 的實作上。

### 水位

Commit 不變（`6d04a1b`）；PR `#2154`→`#2161`；Issue 不變（`#2157`）；分支軸未開。

## 2026-10-30：依賴新鮮度逐項裁決

本輪只裁決根目錄 `package.json` 的依賴宣告；不變更 Node 最低支援政策、不升級依賴、不調高宣告下限，也不新增延後設定檔。

### 檢查語意與排程政策

- 實跑 `python tools/check_dependency_freshness.py --strict`：20 個套件中 9 個 `OUTDATED`、11 個 `OK`，沒有 `CHECK_FAILED`，exit 1。明細保存在工具產生且已忽略的 `dependency-freshness-report.md`。
- `OUTDATED` 只表示「宣告下限的 major 小於 npm latest 的 major」，不代表鎖檔過期、存在漏洞或新版不相容；同 major 的 minor／patch 落後仍是 `OK`。本表版本為本輪 npm registry 查詢快照。
- 工具不讀本文件，也沒有延後豁免機制。以下裁決完成後，strict 仍應 exit 1；不得把裁決完成宣稱為新鮮度全綠。
- `.github/workflows/dependency-freshness.yml` 月排程執行非 strict 模式：只要查詢完成，即使有 `OUTDATED` 仍 exit 0；查詢失敗則 exit 2。月排程是查詢健康檢查，人工 strict 加本文件負責逐項裁決，兩者用途不同，維持現有工具與排程。

### 每個 OUTDATED 套件的裁決與重看條件

各列均為**已延後**，不是已證實新版不可用。未實際安裝或測試下列候選新版；相容性理由以 npm metadata 與本 fork 現有呼叫點為準。

| 套件 | 宣告 → npm latest | 延後理由與證據 | 重看條件 |
| --- | --- | --- | --- |
| `@inquirer/core` | `^11.2.1` → `12.0.6` | 新版 engines 仍涵蓋 Node 20.19，不能用 Node 下限作為阻擋理由。但 `src/prompts/searchable-multi-select.ts`、`src/ui/welcome-screen.ts` 直接用 prompt hooks，測試也 mock core；大版本需驗證鍵盤、渲染與退出行為。最新 prompts 8.7.5 的 select 5.2.8 已依賴 core 12.0.6，後續應一起檢查直接與間接版本。 | 舊版需安全修補，或安排 core 12 相容驗證；須通過 searchable-multi-select、welcome-screen 與完整測試，並驗證 Windows 終端互動後才升級。 |
| `chalk` | `^5.6.2` → `6.0.1` | 最新 engines 為 `>=22`，排除目前承諾的 Node 20.19；符合 `.github/dependabot.yml` 的 major ignore 理由。 | 維護者核准放棄 Node 20，或 5.x 有無法修補的安全警示；依 Node 支援政策遷移列統一處理 engines、CI、文件與 ignore。 |
| `commander` | `^14.0.0` → `15.0.0` | 最新 engines 為 `>=22.12.0`，排除 Node 20.19；屬執行期依賴，不能只因新鮮度提高產品最低版本。 | 維護者核准 Node 政策遷移，或 14.x 無法取得必要安全修補；升級時驗證 CLI 參數、help、錯誤與退出碼及全套測試。 |
| `glob` | `^13.0.6` → `14.0.3` | 最新 engines 為 `18 || 20 || >=22`，並未排除 Node 20。本 fork 的 `src/core/artifact-graph/outputs.ts` 直接使用 `Glob`、`globSync`，有 brace、globstar、junction 與專案外路徑防護；大版本不能只以可安裝判定安全。 | 13.x 出現無法修補的安全警示，或安排 glob 14 的 confinement 相容驗證；須先通過 outputs／artifact-graph 的 Windows 路徑安全回歸，再跑全套測試。 |
| `@types/node` | `^20.19.43` → `26.6.6` | 型別 major 刻意對齊最低 Node 20 API；升到 26 可能讓型別檢查放過 Node 20 沒有的 API。符合 Dependabot major ignore；這是開發期型別政策，不是 npm engines 衝突。 | 維護者調整最低 Node major，或新版工具的必要 peer 要求使 Node 20 型別無法保留；型別與 runtime 支援政策一起裁決，通過型別檢查與最低版本測試。 |
| `@vitest/ui` | `^4.1.12` → `5.0.5` | 最新 peer 要求 `vitest: 5.0.5`，不能單獨與現有 vitest 4.1.12 配對；跟隨下列 vitest 裁決。 | vitest 5 的 Node／型別政策條件成立，並與 vitest 升至相同版本；驗證 UI 啟動與完整測試。 |
| `typescript` | `^6.0.3` → `7.0.2` | 鎖定的 `typescript-eslint@8.67.0` peer 為 `>=4.8.4 <6.1.0`，未接受 TypeScript 7；新版還改為平台套件與 exports，`build.js` 使用 `require.resolve('typescript/bin/tsc')`，不能假設舊路徑可用。符合 Dependabot major ignore。 | typescript-eslint 明確支援 7.x，且驗證 build.js 與安裝腳本可解析新編譯器；須通過 Windows 安裝、build、型別、lint、package-install-scripts 與全套測試。 |
| `vite` | `^7.3.7` → `8.3.5` | 最新 engines 仍涵蓋 Node 20.19，且 vitest 4.1.12 的 peer 已接受 vite 8；先前「等待 peer 相容」條件已成立，不能再當未成立理由。仍延後到獨立遷移驗證：Vite 8 metadata 使用 rolldown，與 7.x 建置鏈不同，本輪未驗證。 | 安排 Vite 8 遷移，或 7.x 出現無法修補的安全警示；可先與 vitest 4 配對測試，不必等待提高 Node 下限。升級須通過 Windows frozen install、build、完整測試並核對鎖檔及 Nix hash。 |
| `vitest` | `^4.1.12` → `5.0.5` | 最新 engines 為 `^22.12.0 || ^24.0.0 || >=26.0.0`、Node 型別 peer 為 `^22.0.0 || >=24.0.0`；與目前 Node 20 測試及 `@types/node@20` 政策不符。與 UI 必須同版；Vite peer 已接受 6.4／7／8，並非等待 Vite peer 相容。 | 維護者核准開發／測試環境改用受支援 Node 與型別（可另定 CLI 最低版），或 4.x 無法取得安全修補；同步 UI，通過完整測試、型別、lint、build 與 Windows gate。 |

版本與 engines／peer 來源為 npm 官方 registry 的本輪回應：
[core](https://registry.npmjs.org/@inquirer/core/12.0.6)、[prompts](https://registry.npmjs.org/@inquirer/prompts/8.7.5)、[select](https://registry.npmjs.org/@inquirer/select/5.2.8)、[chalk](https://registry.npmjs.org/chalk/6.0.1)、[commander](https://registry.npmjs.org/commander/15.0.0)、[glob](https://registry.npmjs.org/glob/14.0.3)、[Node types](https://registry.npmjs.org/@types/node/26.6.6)、[UI](https://registry.npmjs.org/@vitest/ui/5.0.5)、[TypeScript](https://registry.npmjs.org/typescript/7.0.2)、[typescript-eslint](https://registry.npmjs.org/typescript-eslint/8.67.0)、[Vite](https://registry.npmjs.org/vite/8.3.5)、[Vitest 4](https://registry.npmjs.org/vitest/4.1.12)、[Vitest 5](https://registry.npmjs.org/vitest/5.0.5)。

### 本輪驗證

- `pnpm install --frozen-lockfile`：exit 0，prepare 編譯成功，結尾 `Done in 6.2s using pnpm v10.34.5`；宣告與鎖檔未變更。
- `pwsh -NoProfile -File tools\dev_check.ps1`：exit 1。Python 工具編譯、15 個維護工具測試、Markdown 連結與 4 個 fork hygiene 測試均通過；最後輸出 `Upstream baseline watermark check failed with exit code 1`。上游 commit behind 0，但有 5 筆新 PR、6 筆新 issue 待審，屬本輪範圍外，不變更水位。完整輸出保存在已忽略的 `dependency-review-dev-check.log`。
- 本輪只改文件，未修產品或工具 bug，先紅後綠不適用；既有 freshness 測試在上述 gate 通過，含 strict 對 OUTDATED 回 1、查詢失敗不算成功的契約。產品 CHANGELOG 與全庫風險快照 REVIEW.md 無需調整。

## 2026-10-30：補審上游 5 筆 PR 與 6 筆 issue

本輪接續上述依賴裁決，保留原內容。審查基點為 fork `3f260c7fcaa432ecd65e51bfd42ab0895cb045d2`（2026-10-30 唯讀查詢 `SanHsien/OpenSpec` 的 `main` 與本機 HEAD 相同）。上游 `main` 仍為 `6d04a1b58dedc95729d34e4f223d9d483aae210a`，沒有新 commit。用 `gh pr view`、`gh api .../pulls/<number>/files` 讀 PR 說明、檔案與產品差異，並用 `gh issue view` 讀 issue 本文及關閉理由；未向上游寫入、未合併程式。

### PR 逐筆裁決

下表為 2026-10-30 第二輪重審結果：#2168／#2169／#2170／#2171／#2174 對應缺口已在本 fork 共用模板修補（agent 指示層，非 CLI 執行期防護），#2172 維持 defer。狀態與 head 為本輪查詢快照。

| PR／狀態／head | 裁決 | 本 fork 的證據與比對理由 | 重看條件 |
| --- | --- | --- | --- |
| [#2168](https://github.com/Fission-AI/OpenSpec/pull/2168)／open／`c97915377ad80f6295006374ba880a91b0807368` | 部分採用／已自行修補 | archive、bulk-archive、sync 工作流已改為依 `outputPath` 位於 `specs/` 判定自訂 artifact id，不再寫死 `specs`。最新 head 新增 `apply`／`archive` 保留指令停止防護；本 fork 現有自訂 id 與非 specs 契約已由 `test/core/templates/containment-and-custom-id.test.ts` 驗證，行為健全。重新釘住新 head。 | 已納入保留 id 停止防護（`sync-specs.ts`，由 `containment-and-custom-id.test.ts` 的 "disallows operation instructions (apply, archive) as artifact rules" 釘住）；上游合併或關閉時重審差異。 |
| [#2169](https://github.com/Fission-AI/OpenSpec/pull/2169)／closed／`18e6bc87bda8fb75dc66520977de402e3e337f6c` | 已自行修補（指示層） | 上游雖以不支援 symlink 關閉，本 fork 已在模板 agent 指示層補足 Step 4.b `fs.realpath` 目錄防逃逸檢查與 Guardrails 寫入防護，於 agent 指示層要求不寫入專案外 main spec。由 `test/core/templates/containment-and-custom-id.test.ts` 驗證。 | 上游若重新討論 symlink/junction 安全策略時重審。 |
| [#2170](https://github.com/Fission-AI/OpenSpec/pull/2170)／open／`ec439694116e2d98c927665d7ce4b611b0788e5f` | 已自行修補 | 最新 head 補充了 docs-lab 與詳細測試。本 fork 已於 `apply-change.ts` 共用模板落實非空 `warnings` 暫停門檻、修復後重新獲取指示、以及任務迴圈中新告警暫停邏輯，由 `test/core/templates/apply-warnings-gate.test.ts` 驗證，依本 fork 結構適配。重新釘住新 head。 | 上游合併或告警結構變動時重審。 |
| [#2171](https://github.com/Fission-AI/OpenSpec/pull/2171)／open／`61fde7c6ecbb279665af1c240cf290dc6d045553` | 已自行修補 | 本 fork 已於 `apply-change.ts` 將 blocked 狀態之提示選擇嚴格限制在 `missingPrerequisites`，不提供無關的 ready artifact，由 `test/core/templates/apply-blocked-selection.test.ts` 驗證。維持釘住。 | 上游合併或依賴格式變動時重審。 |
| [#2172](https://github.com/Fission-AI/OpenSpec/pull/2172)／open／`945a4b355f1314b2c67732994958166ccb7aaa11` | defer | 最新 head 完善了相對路徑 ZDOTDIR 回退 `~/.zshrc`、chmod 0o444 卸載測試等。本 fork 目前維護重點為 Windows 原生環境，暫無 POSIX/Zsh completion 載入驗收需求，維持 defer。重新釘住新 head。 | 有 ZDOTDIR 使用需求或安排 POSIX completion 驗收時重審。 |
| [#2174](https://github.com/Fission-AI/OpenSpec/pull/2174)／open／`634908e4d436b53c6ce4f7878c64c3cf5c87837b` | 已自行修補對齊 | 上游針對 #2173 提案修正，限定只有 `specs/<capability-path>/spec.md` 為 delta spec，遇含 delta 標頭之 stray files 則停止／阻擋，無 delta 標頭之筆記檔案則排除不報錯。本 fork 已落實相同規則，並採用「report the offending file's path」對齊上游精神，由 `test/core/templates/delta-spec-shape.test.ts` 驗證。釘入 monitored。 | 上游合併時重審。 |

### Issue 逐筆裁決

| Issue／狀態 | 裁決 | 理由與本 fork 對照 | 重看條件 |
| --- | --- | --- | --- |
| [#2163](https://github.com/Fission-AI/OpenSpec/issues/2163)／open | 已自行修補 | 自訂 schema 把 delta artifact 命名為其他 id 時 archive 漏同步；本 fork 已在 sync、archive、bulk-archive 模板中依 `outputPath` 位於 `specs/` 判定自訂 artifact id，不再寫死 `specs`。由 `test/core/templates/containment-and-custom-id.test.ts` 驗證。 | 上游 PR #2168 合併或有規格變更時重審。 |
| [#2164](https://github.com/Fission-AI/OpenSpec/issues/2164)／closed（not planned） | 已自行修補 | 已讀維護者關閉留言（symlink 非官方支援），但防止外部路徑寫入仍屬安全底線。本 fork 在 agent 指示層補足 Step 4.b `fs.realpath` 目錄防逃逸檢查與 Guardrails 寫入防護。由 `test/core/templates/containment-and-custom-id.test.ts` 驗證。 | 上游重新開啟或調整路徑安全政策時重審。 |
| [#2165](https://github.com/Fission-AI/OpenSpec/issues/2165)／open | 已自行修補 | apply blocked 時可挑到無關 ready artifact；本 fork 已在 `apply-change.ts` 將選擇範圍嚴格限制在 `missingPrerequisites`，由 `test/core/templates/apply-blocked-selection.test.ts` 驗證。 | 上游 PR #2171 合併或有規格變更時重審。 |
| [#2166](https://github.com/Fission-AI/OpenSpec/issues/2166)／open | 已自行修補 | 本 fork 已於 `apply-change.ts` 加入 `warnings` 暫停門檻、修復後重新獲取指示、以及任務迴圈中新告警暫停邏輯，由 `test/core/templates/apply-warnings-gate.test.ts` 驗證。 | 上游 PR #2170 合併或告警結構變更時重審。 |
| [#2167](https://github.com/Fission-AI/OpenSpec/issues/2167)／open | defer | 提案以可見 ID 取代名稱優先匹配，牽涉 parser、validate、archive 與連結語意，並依賴 #1979／已延後的 beta skills #2134；屬產品規格變更，非單純維護補丁。本輪未驗證提案聲稱的歷史重建數據。 | 維護者決定引入穩定 ID，或正式採用 #1979／#2134 前重新審規格；需涵蓋無 ID 向後相容、重複 ID、改名與移除 ID 的回歸。 |
| [#2173](https://github.com/Fission-AI/OpenSpec/issues/2173)／open | 已自行修補 | 本 fork 已於 sync、archive、bulk-archive 限制 delta spec 必須結尾為 `specs/<capability-path>/spec.md`；遇含 delta 標頭之 stray files 則停止／阻擋並以「report the offending file's path」回報，無 delta 標頭之筆記檔案則排除不報錯。由 `test/core/templates/delta-spec-shape.test.ts` 驗證。 | 上游 PR #2174 合併時重審。 |

### 水位與追蹤

- commit 水位不變：`6d04a1b58dedc95729d34e4f223d9d483aae210a`。
- PR 水位推至 `2174`（覆蓋新開 PR #2174）；issue 水位維持 `2173`；日期更新為 `2026-10-30`。
- 6 筆 PR 全部釘入 baseline 的 `monitored`（PR #2168、#2170、#2172 重新釘住最新 head，新增 PR #2174，保留 #2169 與 #2171）。後續 head／狀態漂移會讓 strict 再紅，不以提高水位永久隱藏延後項目。
- ROADMAP 頁首與現況段更新為 10-30、fork SHA `3f260c7fcaa432ecd65e51bfd42ab0895cb045d2`；保留 Node 政策待決列。原依賴裁決列已完成並自 ROADMAP 移除。

### 本輪驗證範圍

- 修改前 `pwsh -NoProfile -File tools\dev_check.ps1`：exit 1，結尾 `Upstream baseline watermark check failed with exit code 1`；完整輸出在已忽略的 `upstream-triage-before.log`。
- 重跑 `python tools/check_dependency_freshness.py --strict`：20 個套件仍為 9 OUTDATED、11 OK、0 CHECK_FAILED，exit 1；原先 9 筆裁決全部保留，工具語意與月排程政策不變，輸出在已忽略的 `upstream-triage-freshness.log`。
- 修改後 `pwsh -NoProfile -File tools\dev_check.ps1`：exit 0，結尾 `WINDOWS DEV CHECK GREEN`；全套 vitest 167 檔通過（1 檔略過，4627 tests）；monitored 6 筆 head／狀態均未漂移。
- 本輪改了 4 個 workflow 模板（apply、archive、bulk-archive、sync）、4 個生成的 `skills/openspec-*/SKILL.md` 與 parity hash，新增 4 個 `test/core/templates/*.test.ts`；修補位於 agent 指示層，CLI 執行期的 realpath 檢查（`src/core/archive.ts`、`src/core/specs-apply.ts`）本輪未改。

## 2026-11-02：上游積壓審查（commit 6d04a1b..27c0515、PR #2176–#2192、issue #2175–#2193、monitored 漂移）

### 起因

`Upstream check` 與 `Windows Dev Check`（後者也比對水位）同因為紅：`python tools/check_upstream_updates.py --strict` exit 1，報 18 個 commit、10 個 PR、8 個 issue 未審，另有 5 個 monitored PR head 漂移。上游 `main` 於 2026-10-30 一次合併了一批已在前幾輪審過的 PR，本輪新增的實質工作只有逐筆對帳。

### 四個面向

| 面向 | 查法 | 結果 |
| --- | --- | --- |
| Commit | `git fetch upstream`，`git log 6d04a1b..upstream/main`（18 筆，tip `27c0515724decc633818c735ee596481eec78a8b`） | 18 筆全是已審 PR 的 squash 結果或 Dependabot／release bot，逐筆對應見下表 |
| PR（`--state all`） | 檢查器與 `gh pr view` | 新 10 筆（#2176–#2192，缺號為 issue），逐筆讀 metadata；#2192 與 5 個 monitored 另讀目前 head 的完整 diff |
| Issue（`--state all`） | 檢查器與 `gh issue view` | 新 8 筆（#2175–#2191） |
| 分支 | 未開分支軸（baseline 無 `check_branches`），上游新增 `fix/minimatch-ghsa-g3hv` 對應 PR #2192，不另列 | 不適用 |

### Commit 對帳（18 筆）

| Commit | 對應 PR | 結論與證據 |
| --- | --- | --- |
| `d68fc51` | #2160 | 已於 2026-10-28 判不適用（獨立執行檔安裝器與發布，本 fork 無對應檔案）。 |
| `a6cd3bc` | #2131 | 本 fork 已自行修補且更嚴：`src/core/parsers/code-fence.ts:23-26` 以 `line.slice(fenceMatch[0].length).includes('`')` 判定，不依賴 `(.*)$`，CRLF 行不會失效；與上游 tip 只差 7 行註解與排版。2026-10-28 已記。 |
| `cb1adee` | #2133 | 已自行修補：`spec-structure.ts` 的 `REQUIREMENT_HEADER` 用 `###\s*Requirement:`，有 `test/core/parsers/spec-structure-unspaced-header.test.ts`。2026-10-28 已記。 |
| `ae7ad75` | #2127 | 核心已自行修補（`readConfigParseError` 與 `validate.ts` 的 `unparseable_config` 失敗路徑，有 `test/commands/validate-unparseable-config.test.ts`）。上游合併前最後一個 commit 另區分「路徑存在但讀不了」（`unreadable_config`，例如 config 路徑是目錄），本 fork 這種情況仍 exit 1，只是訊息寫「Could not parse」；屬訊息精度，不採用。重看條件：有人回報被這個訊息誤導。 |
| `18a75a5` | #2077 | 先前已判新功能（store discovery，見 `docs/DECISIONS.md` 561 行）、不採用；本輪合併的是「依 origin 名稱建議 store」，仍是功能擴張，沿用。 |
| `dc37609` | #2079 | 先前已判新功能（見同一行；scenario 缺 WHEN／THEN 的警告，會改變 `validate` 對既有規格的輸出），沿用。重看條件：維護者要把 validate 加嚴。 |
| `c499010` | #2178 | **採用**，見下節。 |
| `33c6f93` | #2159 | 2026-10-28 已延後，ROADMAP 近期表「決定 Node 最低支援版本」；現已在上游合併（`engines` 改 `>=22.12.0`），fork 的 `package.json` 仍是 `>=20.19.0`。上游合併不改變「破壞性支援政策須維護者決定」的結論；本機 Node 為 v26.12.1，沒有阻擋理由，但這是維護者的決定。 |
| `05cc75f` | #2172 | 2026-10-30 判 defer（本 fork 重點是 Windows，無 ZDOTDIR 使用需求），PR 在 2026-10-30 22:51Z 合併，最終 head `b008daa`。與 pinned head 差 2 個 commit、1 個檔案（`test/core/completions/installers/zsh-installer.test.ts` +3），只加「以 root 執行或檔案仍可寫時跳過唯讀卸載測試」。結論不變，ROADMAP 對應列證據改為已合併。 |
| `6368683`、`e55e533` | #2158、#2179 | 依賴升級。#2158 已於 2026-10-28 判跳過；#2179（typescript-eslint 8.71.2→8.72.0，`flake.nix`＋lockfile 68 行）同類，由本 fork 的依賴新鮮度流程處理（2026-10-30 逐項裁決表）。fork `package.json` 為 `typescript-eslint ^8.65.0`、`vite ^7.3.7`、`eslint ^10.5.0`。 |
| `d924004`、`50949cd`、`4abbb37` | #2149、#2153、#2183 | Actions 群組與 website 依賴群組，先前已判（`docs/DECISIONS.md` 579 行）由本 fork 自己的 Dependabot 與 SHA 釘選處理（#2183 是同一群組的後續批次）。 |
| `0c3d1c6` | #2161 | 2026-10-28 已判不適用（上游 `openspec.dev` routing Worker）。 |
| `625834c` | #2107 | 先前已判上游社群文件，略過（`docs/DECISIONS.md` 569 行）。 |
| `ebdd9a5` | #2128 | 先前已判上游自己的 `openspec/` 內容整理，不同步（`git diff --stat upstream/main -- openspec/changes` 顯示 151 檔差異，fork 不追）。 |
| `27c0515` | #2176 | Version Packages（release bot），只合併 changeset 並改版本，不追。 |

### 本輪新 PR 逐筆（採用 1、不適用／略過 9）

| 上游 | 結論 | 證據與觸發條件 |
| --- | --- | --- |
| #2178（merged，head `183e820`；`test/commands/store-git.test.ts`、`store-remote.test.ts` 各 +5/-1，`clay-good`） | **採用** | 這兩個測試檔要 spawn 大量真實 git，Windows 啟動慢，預設 `testTimeout` 10 秒（`vitest.config.ts:53`）會讓單一測試逾時；本 fork 以 Windows 為主要環境，直接相關。原 diff 對 fork 的這兩個檔案能乾淨套用（`git apply --check` 通過），所以以原 diff 套用（`git apply`），只加 `describe` 層 `timeout`：win32 30 秒、其他 10 秒，沒有碰全域 timeout。 |
| #2176（merged，release bot，10 檔 +29/-47） | 略過 | 只刪 `.changeset/*.md` 並改版本，是上游發版機制。 |
| #2177（closed 未合併，Dependabot，`pnpm-lock.yaml` +67/-67） | 略過 | typescript-eslint 8.72.0 的 lockfile-only 版本；被 #2179 取代，同依賴新鮮度流程。 |
| #2179（merged，`flake.nix`、`pnpm-lock.yaml`） | 略過 | 見上。 |
| #2181、#2182（open，Dependabot，`@vitest/ui`、`vitest` 4.1.12→5.0.3） | 略過（沿用既有裁決） | 2026-10-30 依賴表（`docs/DECISIONS.md` 664、667 行）已延後 vitest 5：需要 Node 22+ 與 `@types/node` 政策變更，且 `@vitest/ui` 必須同版；上游這兩個 Dependabot PR 是 5.0.3，非新資訊。 |
| #2183（merged，website 依賴群組） | 略過 | 本 fork 不部署上游網站。 |
| #2188（open，Dependabot，typescript-eslint 8.72.0→8.72.1，lockfile-only） | 略過 | 同 #2179。 |
| #2189（open，Dependabot，website 依賴群組 3 項） | 略過 | 同 #2183。 |
| #2192（open，head `3c462b3`，`flake.nix`＋`pnpm-lock.yaml`＋`pnpm-workspace.yaml` +21/-8，`clay-good`） | defer（附觸發條件） | 針對 GHSA-g3hv-75wg-m249（minimatch <11.0.1，globParts 放大 DoS，severity medium；已以 `gh api advisories/GHSA-g3hv-75wg-m249` 確認）用 pnpm override 強推 `minimatch>=11.0.1`。diff 掃描 0 命中。上游自己註明只在開發依賴（eslint、`@eslint/config-array`、`@typescript-eslint/typescript-estree` 都 pin `^10.x`），不進發布的 CLI。本 fork 的 `pnpm-lock.yaml` 也是 `minimatch@10.2.6`（1068、2290 行），同樣只經 dev 依賴；`gh api repos/SanHsien/OpenSpec/dependabot/alerts?state=open` 回 0 筆。強推跨大版本的 override 會讓 eslint 系列用不在其 peer 範圍的 minimatch，須實際跑 lint 才知道，而且沒有任何告警。觸發條件：本 fork 出現 minimatch 的 Dependabot 告警，或 eslint 系列放寬到 `>=11`。釘入 `monitored`（`pr#2192`）。 |

### Issue 逐筆

| Issue | 結論 | 理由與本 fork 對照 |
| --- | --- | --- |
| #2175 | 跳過 | 功能提案：把開發團隊／組織偏好納入 `tasks.md` 產生，屬產品方向，無缺陷、無 Windows／CJK 面向；`config.yaml` 的 `rules:` 已是現有擴充點。 |
| #2180 | 跳過（觀察） | Pi 同時掃描 `.pi/skills/` 與 `.agents/skills/`，兩份同名 skill 造成啟動警告；回報者自己寫「功能上無害」。fork 有 `pi.ts` 與 `oh-my-pi.ts` adapter，但這是上游 delivery 設計取捨，沒有 fork 缺陷。重看條件：fork 使用者回報或上游改 delivery 模式。 |
| #2184、#2185、#2186 | 不適用 | 都是 `openspec version --check`。`grep -rn "version --check" src` 在 fork 無命中，`src/commands/` 也沒有 `version` 命令檔。 |
| #2187 | 略過 | 社群 schema 登記（specwright），上游社群文件。 |
| #2190 | 略過 | Showcase（herdr-openspec），上游社群宣傳。 |
| #2191 | 跳過 | 功能請求：opt-in DFMEA 支援，涉及 design／implementation／verification 三個階段，產品範圍擴張。 |
| #2193（open，2026-11-02 開，0 則留言） | 跳過 | 功能提案：monorepo 支援（每個 app 一份 `apps/<app>/openspec/` 或根目錄 `openspec/<app>/`），無缺陷、無 Windows／CJK 面向。本 fork 已有 root 選擇機制（`src/core/openspec-root.ts`、`root-selection.ts`），上游 PR #1992（root 連接，見 `docs/DECISIONS.md` 332 行）已列「跟隨上游」；`docs/existing-projects.md:115` 記載現行建議是單一根目錄 `openspec/`。重看條件：上游採用提案或 #1992 合併發行。 |

### 已 monitored 的 5 筆 PR（判準八，取目前 head）

全部是 fast-forward（`compare` 舊 head...新 head 為 `ahead`、`behind_by` 0，沒有 force-push）；5 個目前 diff 都對 `\S\s{40,}\S`、`eval(`、`new Function(`、`globalThis`、200 字元以上 base64 形字串掃描，0 命中。

| PR | 舊 head → 新 head | 新增內容 | 結論 |
| --- | --- | --- | --- |
| #2168（open） | `c979153` → `8b9bb13`（2 commits，7 檔） | 兩個 skills 修正：delta 路徑以「回報的 `specs/` 下路徑」計入、sync 清單只保留 `specs/` 下回報的路徑；改 3 個 workflow 模板與 `skill-templates-parity.test.ts`。 | 已自行修補維持。fork 的 archive／bulk-archive／sync 模板依 `outputPath` 位於 `specs/` 判定，與上游收斂後的規則一致；重新釘住 `8b9bb13`。 |
| #2170（open） | `ec43969` → `ae501b2`（1 commit，5 檔） | 「修復後告警又回來時再問一次」，`apply-change.ts` +2/-2 與測試。 | 已自行修補維持。fork 的 `apply-change.ts` 已有「任務迴圈中新告警暫停」，由 `test/core/templates/apply-warnings-gate.test.ts` 釘住；重新釘住 `ae501b2`。 |
| #2171（open） | `61fde7c` → `74eb93f`（9 commits，6 檔） | 與 #2170 合併，加 `all_done` 前先查告警、完成時重列未解告警、修復後重跑 apply instructions；`apply-change.ts` +4/-1 與 `apply-warnings-gate.test.ts` +77。 | 已自行修補維持。#2171 原本的重點（blocked 狀態只從 `missingPrerequisites` 選提示）fork 已有 `test/core/templates/apply-blocked-selection.test.ts`；這次新增的是 #2170 的變體，重新釘住 `74eb93f`。 |
| #2172（**merged**，`05cc75f`） | `945a4b3` → `b008daa`（2 commits，1 檔） | 只加測試跳過條件，見 commit 對帳。 | defer 不變；狀態改 `merged`。釘住 `b008daa`／`closed`（檢查器以 `closed` 標示非 open）。 |
| #2174（open） | `634908e` → `1da8a50`（11 commits，13 檔） | 上游把規則改成「依輸出路徑找 delta spec，不看 `specs` artifact id」，合併了 #2168，並在最後一個 commit `1da8a50` 把「遇到擺錯位置的 delta」改交給 `openspec validate`，不在 skill 內停止。 | 已自行修補維持，但**與上游方向分歧**：fork 的 `archive-change.ts:101`、`bulk-archive-change.ts:81` 仍是「stray file 含 delta 標頭就停止並回報路徑，無標頭的筆記檔排除」。fork 的做法在 agent 指示層擋得更早，不依賴使用者先跑 validate；沒有理由跟上游退回。重看條件：上游合併 #2174 且 `validate` 對 stray delta 的檢查落地。重新釘住 `1da8a50`。 |

### 程式變更

只有 `test/commands/store-git.test.ts`、`test/commands/store-remote.test.ts` 兩個測試檔各加 5 行（#2178）；沒有改 `src/`、模板、manifest、workflow 或檢查器。

### 水位

Commit 水位 `6d04a1b`→`27c0515724decc633818c735ee596481eec78a8b`；PR 水位 `#2174`→`#2192`；issue 水位 `#2173`→`#2193`（審查中新開的 #2193 一併裁決）；日期 2026-11-02。`monitored` 現為 7 筆：#2168、#2170、#2171、#2172、#2174 重新釘住目前 head，#2169 維持原釘（`18e6bc8`，closed），新增 #2192。水位只表示已讀取並有結論，不表示延後項目已處理。

## 2026-11-04：上游增量審查（commit 27c0515..2bd5bc3、PR #2194、issue #2195、monitored 漂移）

### 起因

`Upstream check` 在 2026-11-02 08:52Z 的排程轉紅（10-28 手動執行是綠）。工作流程本身沒壞：日誌顯示檢查器正常執行並以 `--strict` exit 1，原因是當時有 18 個 commit、10 個 PR、8 個 issue 與 5 個 monitored 漂移未審。該批已在同日 `4d680ab5`／`5e27c6d9` 審完，但排程之後沒有再跑，所以最近一次結果仍是紅。審完後上游又前進，本輪處理新增的部分。

### 四個面向

| 面向 | 查法 | 結果 |
| --- | --- | --- |
| Commit | `git fetch upstream main`，`27c0515..upstream/main` | 1 筆：`2bd5bc3`（#2192 的 squash） |
| PR | 檢查器與 `gh pr view` | 新 1 筆：#2194 |
| Issue | 檢查器與 `gh issue view` | 新 1 筆：#2195 |
| Monitored | 檢查器 | `pr#2170` open→closed、`pr#2192` open→closed（已合併，head 不變） |

### 逐筆裁決（採用 0、略過 3）

| 上游 | 結論 | 證據與觸發條件 |
| --- | --- | --- |
| `2bd5bc3`／#2192（merged，`flake.nix`＋`pnpm-lock.yaml`＋`pnpm-workspace.yaml`） | 略過（維持 11-02 的 defer 與觸發條件） | 合併後內容與 11-02 讀過的 head `3c462b3` 相同，沒有新資訊。`gh api repos/SanHsien/OpenSpec/dependabot/alerts?state=all` 對 minimatch 回 0 筆（含已關閉），fork 的 `pnpm-lock.yaml` 仍是 `minimatch@10.2.6`，只經 eslint 開發依賴，不進發布的 CLI；觸發條件（出現 minimatch 告警，或 eslint 系列放寬到 `>=11`）未成立。上游的 `flake.nix` hash 是它自己鎖檔的 hash，不能抄。`pr#2192` 重新釘為 closed。 |
| #2194（open，`flake.nix`＋`package.json`＋`pnpm-lock.yaml`，取代 #2148／#2181／#2182／#2188） | 略過（沿用 2026-10-30 依賴表） | 核心是 vitest／`@vitest/ui` 升 5.0.5 並把 `@types/node` 升到 `^22.12.0`，前提是最低 Node 改 22；fork 的 `package.json` `engines` 仍是 `>=20.19.0`，Node 最低版本是 ROADMAP 待決事項。與 `docs/DECISIONS.md` 663–667 行的 `@types/node`、`@vitest/ui`、`vitest` 重訪條件相同，未成立。其餘兩個 patch 升級（typescript-eslint、`@inquirer/core`）由 fork 自己的依賴新鮮度流程處理，鎖檔與 `flake.nix` 基底不同，不抄。 |
| issue #2195（open，要求對「未識別的 delta 區段」加 opt-in 嚴格模式使 `validate`／`archive` 失敗） | 略過 | 在 fork 的 `dist` 以暫存目錄重現：`ADDED`＋`DEPRECATED` 兩區段的 change，`validate --all` 與加 `--strict` 都 exit 0，連警告也沒有。上游多出的警告來自 #2054（`1bce87f8`），已在 2026-10-26 判「archive 行為變更」延後；#2195 是在那個警告之上要求加嚴，屬功能擴張，前提尚未採用。重訪條件：採用 #2054，或維護者要把 `validate` 加嚴（同 #2079 的重看條件）。 |

### Monitored 重新釘住

| 項目 | 變化 | 結論 |
| --- | --- | --- |
| #2170 | head `ae501b2`→`7f66373`，open→closed | 作者承認「由 CLI 擋 ready」的做法方向不對，關閉並併入 #2134（讓 beta skills 在動工前先判斷要不要寫 spec）。fork 在 `apply-change.ts` 共用模板的 `warnings` 暫停門檻（`test/core/templates/apply-warnings-gate.test.ts`）維持不動；重新釘為 closed。#2134 另列待讀，若其合併再審。 |
| #2192 | state open→closed | 見上列，head `3c462b3` 不變。 |

### 水位

Commit 水位 `27c0515`→`2bd5bc3be964404657439f538857fcdf550f7398`；PR 水位 `#2192`→`#2194`；issue 水位 `#2193`→`#2195`；日期 2026-11-04。`monitored` 維持 7 筆，僅更新 #2170、#2192 的 head 與 state。水位只表示已讀取並有結論，不表示延後項目已處理。


## 2026-11-08：決定 Node 最低支援版本與遷移條件

維護者已授權代為決定 ROADMAP 近期列「決定 Node 最低支援版本」。

### 決策
維持本 fork 之 Node 最低支援版本為 `>=20.19.0`，暫不跟進上游 `33c6f93` 放棄 Node 20，維持既有 `package.json` engines 宣告。

### 依據與證據
1. **執行期無相容性阻礙**：
   以腳本實算 `pnpm-lock.yaml` 宣告，全鎖檔共有 181 筆 `engines` 宣告（全數包含 `node` 約束）。核心發行之 CLI 執行期 `dependencies` 無任何一筆排除 Node 20.19.0。其中 16 筆 `@inquirer/*` 套件（包含 `@inquirer/core`、`@inquirer/prompts` 等）宣告為 `'>=23.5.0 || ^22.13.0 || ^20.17.0'`，其 `^20.17.0` 條件涵蓋 `>=20.17.0 <21.0.0`，完全相容 Node 20.19.0。真正排除 Node 20.19.0 的僅有開發期工具（`devDependencies`），包括 17 筆發行工具 `@changesets/*`（條件 `^22.11 || ^24 || >=26`）以及 1 筆間接依賴 `@pnpm/deps.graph-sequencer@1100.0.1`（條件 `>=22.13`，由 `@changesets/cli` 引入），皆僅在 CI（以 Node 24 執行）或發行階段使用，不影響使用者以 Node 20.19.0 執行 OpenSpec CLI。
2. **避免破壞既有安裝族群**：雖然 Node 20 LTS 於 2026-04-30 結束維護，但直接將 engines 調高至 `>=22.12.0` 屬重大破壞性政策變更，會使仍處於 Node 20 環境之 npm 使用者無法安裝，在無安全或功能缺陷之情境下不宜過早切斷支援。
3. **安全警示查證無漏洞**：2026-11-08 實查 `gh api repos/SanHsien/OpenSpec/dependabot/alerts?state=open` 與 `gh api repos/SanHsien/OpenSpec/code-scanning/alerts?state=open`，開放告警皆為 0 筆（`[]`），無必須依靠 Node 22 以上版本修復之執行期安全警示。

### 遷移與重訪條件
當下列條件任一成立時，於中期追蹤列啟動「落實 Node 支援政策遷移」：
1. 執行期依賴的 engines 排除 20.19.0；或
2. 出現只在 Node 22+ 修補的 CVE。
屆時之具體移植範圍維持既定計畫：同步修改 `package.json` engines、CI/Security workflow 釘版（5 處）、說明文件與 chalk ignore，不抄上游 matrix 與 binaries.yml。


## 2026-11-08：上游增量審查（commit 2bd5bc3..0fa4a97、PR #2198–#2213、issue #2199–#2216、monitored 查證）

### 起因

`tools/check_upstream_updates.py --strict` 檢出上游 `main` 水位推進至 `0fa4a97`，落後 7 個 commit，另有 8 筆新 PR 與 11 筆新 Issue 待裁決。本輪逐筆審查並推進基線水位至 exit 0。

### 四個面向

| 面向 | 查法 | 結果 |
| --- | --- | --- |
| Commit | `git diff --shortstat 2bd5bc3 0fa4a97` | 7 筆（`3e4d5f0`、`631c911`、`ef170fa`、`c887ab0`、`83053dd`、`a1ae536`、`0fa4a97`），合計 24 檔 +1312/-365 |
| PR | 檢查器與 `gh pr list` / `gh pr view` | 新 8 筆（#2198、#2203、#2204、#2205、#2206、#2207、#2212、#2213） |
| Issue | 檢查器與 `gh issue list` | 新 11 筆（#2199–#2202、#2208–#2211、#2214–#2216） |
| Monitored | 檢查器實查 | 7 筆釘住項目（pr#2168, pr#2169, pr#2170, pr#2171, pr#2172, pr#2174, pr#2192）head 與 state 全數未變，0 漂移 |

### Commit 逐筆裁決（採用 0、略過 7）

| 上游 Commit / PR | 結論 | 證據與觸發條件 |
| --- | --- | --- |
| `3e4d5f0`（#2194，3 檔，`flake.nix` +1/-1、`package.json` +3/-3、`pnpm-lock.yaml` +166/-205） | 略過（維持延後） | 整併 Dependabot 依賴更新並將 `@types/node` 提升至 22（因應上游 #2159 放棄 Node 20）。本 fork 經 2026-11-08 裁決維持 Node `>=20.19.0`，維持既有 `@types/node` 與 vitest 4.1.12，不跟進破壞性 engines 變更；其餘依賴由本 fork 自行管理。 |
| `631c911`（#2189，2 檔，`website/package.json` +3/-3、`website/pnpm-lock.yaml` +80/-68） | 略過（跳過） | 更新文件站依賴（fumadocs-core/ui 16.17.9、`@types/node` 26.6.6）。本 fork 之 CI 與安全掃描明定排除 website（`security.yml:93-99`），未部署文件站，與核心 CLI 執行及測試完全無涉。 |
| `ef170fa`（#2204，5 檔，`.changeset/version-check-ignores-telemetry.md` +5/-0、`openspec/specs/cli-version/spec.md` +17/-3、`src/cli/index.ts` +1/-1、`src/core/version-check.ts` +14/-6、`test/core/version-check.test.ts` +150/-0） | 略過（延後） | 使明確下達 `openspec version --check` 時即便遙測關閉仍執行版本檢查。本改動在上游 PR #2001（commit `56528ea`，`openspec version --check`）基礎上修復；本 fork 於 2026-09-30 裁決將 PR #2001 延後（見 391 行），無 `version` 指令、`checkForCliUpdate` 與 spec，現存之 `src/core/version-check.ts` 僅供 `openspec update` 被動檢查，而 `ef170fa` 明確規範被動檢查維持既有遙測閘門（`The passive check inside openspec update keeps every gate it had`），故改動與本 fork 現況衝突。重訪條件：決定重構本 fork 版本元資料或採用 PR #2001。 |
| `c887ab0`（#2205，11 檔，`.changeset/closed-section-headings.md` +5/-0、`src/core/parsers/change-parser.ts` +3/-2、`src/core/parsers/markdown-parser.ts` +3/-2、`src/core/parsers/requirement-blocks.ts` +19/-8、`src/core/parsers/spec-structure.ts` +5/-3、`src/core/specs-apply.ts` +1/-1、`src/core/validation/purpose-placeholder.ts` +1/-1、`test/core/archive.test.ts` +29/-0、`test/core/parsers/closed-requirement-heading.test.ts` +14/-0、`test/core/parsers/closed-section-heading.test.ts` +157/-0、`test/core/parsers/markdown-parser.test.ts` +36/-0） | 略過（延後） | 支援區段標題帶結尾 `#`（ATX closing `#` runs）。改動涉及 6 個核心解析器檔案及大量測試；本 fork 之 markdown-parser 與 code-fence 具 Windows CRLF 專屬處理機制，直接套用有破壞換行邊界風險，且目前無此需求。重訪條件：本 fork 出現 closing `#` 需求且在 Windows 測試全綠下審慎移植。 |
| `83053dd`（#2207，6 檔，`.changeset/unrecognized-delta-requirement-section.md` +5/-0、`src/core/parsers/requirement-blocks.ts` +34/-9、`src/core/specs-apply.ts` +12/-1、`src/core/validation/validator.ts` +5/-1、`test/cli-e2e/unrecognized-delta-section.test.ts` +79/-0、`test/core/parsers/orphaned-requirements.test.ts` +149/-1） | 略過（維持延後） | 落實 issue #2195，在 validate 時拒絕未識別的 delta requirement 區段。此行為建立在 #2054（已延後）之警告機制上，屬功能擴張；且 fork 在 agent 指示層已有更早之防護機制。重訪條件沿用 11-04 裁決：採用 #2054 或維護者明確指示加嚴 validate。 |
| `a1ae536`（#2206，4 檔，`.changeset/standalone-version-check-releases.md` +5/-0、`docs-lab/reference/cli.md` +9/-9、`src/core/version-check.ts` +108/-37、`test/core/version-check.test.ts` +201/-0） | 略過（不適用） | 使獨立二進位檔之版本檢查僅抓取 GitHub releases 上帶有 SHA256SUMS 的已發行版本（關閉 #2185）。本 fork 未採用獨立執行檔機制（#2137 延後，無 `install.sh`/`install.ps1`），不發布獨立二進位檔，改動不適用。重訪條件：決定採用 #2137。 |
| `0fa4a97`（#2212，6 檔，4 個 changeset 刪除各 5 行、`CHANGELOG.md` +12/-0、`package.json` +1/-1） | 略過（不適用） | 上游發行 bot 自動消耗 changeset 並將版本升至 0.16.1。本 fork 發布流程只在上游跑，不發布至 npm，不直接覆寫版本號與 changeset。 |

### PR 逐筆裁決（採用 0、略過 8）

| PR | 狀態 / Commit | 結論 | 證據與觸發條件 |
| --- | --- | --- | --- |
| #2198 | OPEN（head `c212581`） | 延後 | 允許 openspec-beta skills 取代專案本地 skills。屬 beta skills 體系改動，依賴上游 #2134 重構。維持 ROADMAP 中期「獨立規劃 update 重構與 beta skills」列之延後裁決。重訪條件：啟動 beta skills 重構規劃。 |
| #2203 | OPEN（head `477537c`） | 略過 | 探討生命週期檢查與選擇性審查之非規範性文件提案，無產品程式碼改動。待上游形成正式規格或 PR 再議。 |
| #2204 | MERGED（`ef170fa`） | 略過 | 遙測關閉時仍執行顯式版本檢查，見 commit `ef170fa` 裁決。 |
| #2205 | MERGED（`c887ab0`） | 略過 | 允許標題結尾帶 `#`，見 commit `c887ab0` 裁決。 |
| #2206 | MERGED（`a1ae536`） | 略過 | 獨立二進位版本檢查改查已附檔之 GitHub release，見 commit `a1ae536` 裁決。 |
| #2207 | MERGED（`83053dd`） | 略過 | 拒絕未識別的 delta 區段，見 commit `83053dd` 及 issue #2195 裁決。 |
| #2212 | MERGED（`0fa4a97`） | 略過 | 上游版本發布（0.16.1），見 commit `0fa4a97` 裁決。 |
| #2213 | OPEN（head `43277f4`） | 延後 | 支援跨版本單次 update 升級。改動涉及 `update` 流程，本 fork 具差異維護邏輯。維持 ROADMAP 中期「獨立規劃 update 重構與 beta skills」列延後。重訪條件：啟動 update 重構。 |

### Issue 逐筆裁決（採用 0、略過 11）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2199 | OPEN | 略過 | 社群提案新增 Google EGM Schema，屬第三方社群擴充，不影響核心 CLI。 |
| #2200 | OPEN | 略過 | 補充 RFC 2119 與 RFC 8174 關鍵字規範說明，屬文件細節，待上游落實 PR。 |
| #2201 | OPEN | 略過 | 提議新增 `openspec drift` 指令檢測 git 與 active scope 差異。屬新功能建議，待上游實作評估。 |
| #2202 | OPEN | 略過 | 建議新增 reject/abandon 狀態以區隔 archive。屬狀態機功能提案，待上游規格定案。 |
| #2208 | OPEN | 略過 | 建議為 Windows 提供 winget 安裝管道。本 fork 走本機 npm/git 方式，待上游評估 winget 提報。 |
| #2209 | OPEN | 略過 | 探討 skills 合併，與 #2134/#2198 關聯。維持延後。 |
| #2210 | OPEN | 略過 | 俄語規範關鍵字本地化需求，不影響繁體中文與核心規格。 |
| #2211 | OPEN | 略過 | `retire_capabilities` 中以 `<` 開頭的換行被誤計為未說明內容之邊界 bug。待上游 PR 修正後審查。 |
| #2214 | OPEN | 略過 | Pi coding-agent 安裝時因 `--omit=dev` 導致 prepare 失敗。本 fork 不經由 Pi git 方式發布，不適用。 |
| #2215 | OPEN | 略過 | 減少 task 與 template 間重複指令說明之提案。待上游重構 PR 再議。 |
| #2216 | OPEN | 略過 | `validate <change> --strict` 未檢查 MODIFIED 需求長度導致 archive 階段才報錯之邊界問題。待上游修補。 |

### Monitored 查證

7 筆釘住項目（#2168, #2169, #2170, #2171, #2172, #2174, #2192）狀態與 commit head 完全一致，無任何漂移。

### 水位

Commit 水位 `2bd5bc3`→`0fa4a9705c20ef1c571fe3ded74435733e4b73a1`；PR 水位 `#2194`→`#2213`；Issue 水位 `#2195`→`#2216`；日期 `2026-11-08`。`monitored` 維持 7 筆原釘住狀態。水位只表示已讀取並有結論，不表示延後項目已處理。

## 2026-11-10：上游增量審查（commit 0fa4a97..579fcac、PR #2217–#2225、issue #2220、monitored 查證）

### 起因

`tools/check_upstream_updates.py --strict` 在 2026-11-09 轉紅：上游 `main` 前進到 `579fcac`，落後 5 個 commit，另有 8 筆新 PR 與 1 筆新 Issue 待裁決。此次逐筆審查並把基線水位推進到 exit 0。

### 四個面向

| 面向 | 查法 | 結果 |
| --- | --- | --- |
| Commit | `git diff --shortstat <commit>^ <commit>` | 5 筆（`61d872c`、`a73eabb`、`dd92f90`、`9ca6b77`、`579fcac`），其中 `9ca6b77` 為 41 檔 +6955/-153，其餘 4 筆合計 11 檔 |
| PR | 檢查器與 `gh pr view` | 新 8 筆（#2217、#2218、#2219、#2221、#2222、#2223、#2224、#2225） |
| Issue | 檢查器與 `gh issue view` | 新 1 筆（#2220） |
| Monitored | 檢查器實查 | 7 筆釘住項目（pr#2168、pr#2169、pr#2170、pr#2171、pr#2172、pr#2174、pr#2192）head 與 state 全數未變，0 漂移 |

### 隱藏內容掃描

已讀 `9ca6b77` 與開啟中的 #2223、#2224 的完整 diff（`git show`／`gh pr diff`），並掃零寬與雙向控制字元、新增行內的 HTML 註解、`curl | sh`、`iex`、`dangerously`、`bypassPermissions` 與提示注入字句。結果：零寬字元只出現在程式碼的 BOM 跳脫正規式（`generated-fingerprint.ts` 與兩個測試檔，用來測 BOM 容忍）；HTML 註解只是 `<!-- OPENSPEC:START/END -->` 標記與測試資料；其餘特徵 0 筆。#2224 的 3 個檔案全是 `docs-lab/team-trial/` 新增文件。

### Commit 逐筆裁決（採用 0、部分採用 1、略過 4）

| 上游 Commit / PR | 結論 | 證據與觸發條件 |
| --- | --- | --- |
| `61d872c`（#2222，2 檔，`.github/workflows/binaries.yml` +11/-0、`scripts/binary/install.ps1` +8/-3） | 略過（不適用） | 修獨立二進位安裝腳本在 Windows PowerShell 偵測不到 CPU 的問題。本 fork 沒有 `scripts/binary/install.ps1` 也沒有 `binaries.yml`（#2137 已延後），改動沒有落點。重訪條件：決定採用 #2137。 |
| `a73eabb`（#2221，2 檔，`flake.nix` +1/-1、`pnpm-lock.yaml` +227/-190） | 略過 | 只動上游 lockfile 與 flake 雜湊，`package.json` 未變。本 fork 的 lockfile 與依賴由 `check_dependency_freshness.py` 與 2026-10-30、11-08 的逐項裁決自行管理，不照搬上游 lockfile。 |
| `dd92f90`（#2219，2 檔，`website/package.json` +5/-5、`website/pnpm-lock.yaml` +313/-319） | 略過 | 文件站依賴更新；本 fork 的 CI 與安全掃描排除 website，理由同 11-08 對 `631c911` 的裁決。 |
| `9ca6b77`（#2213，41 檔 +6955/-153：`src/core/update.ts` +195/-50、`legacy-cleanup.ts` +141/-13、新增 `released-output-sweep.ts`、`shared/command-reconcile.ts`、`shared/generated-fingerprint.ts`、4010 行的 `released-generated-fingerprints.ts`，另含 `.gitattributes` +8、`ci.yml` +36） | 部分採用：command 刪除保護；其餘延後 | 讓 `openspec update` 能從任何舊版一次升級，並預告 command 檔在 2.0 移除。本 fork 的同名檔已大幅分歧：忽略 CR 後與上游 `0fa4a97` 版本相比，`update.ts` 有 569 行不同、`legacy-cleanup.ts` 285 行、`init.ts` 80 行、`migration.ts` 157 行、`tool-detection.ts` 90 行，直接移植等於重做 update 流程。判斷與 11-08 它仍開啟時相同，改變的只是它已合併為 `9ca6b77`（head `76a7009e`）。已採用的部分：1.17.0 changelog 記載的「切到 skills only 不再刪使用者改過的 command 檔」。fork 原本的 `removeCommandFiles`／`removeUnselectedCommandFiles` 無條件 unlink，會丟資料；現改為 `src/core/shared/command-removal.ts`，刪除前比對現行產出（忽略 CRLF 與 BOM），內容不同、為 symlink 或無法比對就保留並警告，不搬上游 4010 行 fingerprint 表，所以舊版產出的未改檔會被保守地保留而非刪除。`init.ts` 同路徑一併套用，測試見 `test/core/shared/command-removal.test.ts` 與 `test/core/update.test.ts`。其餘（一次升級、released-output 清掃、deprecation 提示）維持 ROADMAP 中期「獨立規劃 update 重構與 beta skills」列。重訪條件：啟動 update 重構，或有使用者從 0.12 後的舊版直接升級而失敗。 |
| `579fcac`（#2225，5 檔，3 個 changeset 刪除各 5 行、`CHANGELOG.md` +12/-0、`package.json` +1/-1） | 略過（不適用） | 上游發行 bot 消耗 changeset 並升版到 1.17.0；本 fork 不發布、不覆寫版本號，理由同 11-08 對 `0fa4a97` 的裁決。 |

### 延後項重評：`ef170fa`（#2204）

ROADMAP 與 11-08 裁決記載它延後到「決定重構本 fork 版本元資料或採用 PR #2001」。實查 `gh pr view 2001`：#2001 在 2026-09-29 已於上游合併（commit `56528ea`），不是新變化——09-30 裁決延後時對應的就是這個 commit。觸發條件指的是本 fork 自己決定採用，而 `src/` 內至今沒有 `checkForCliUpdate`，這次也沒有維護者決定採用，所以條件未成立，`ef170fa` 維持延後。順手更正：09-29 表格（本檔 `## 2026-09-29：採用上游 #2004` 下「PR #2001 … 跟隨上游（OPEN」那列）是當時的描述，上游狀態現為 MERGED，不改寫歷史。

### PR 逐筆裁決（採用 0、略過 8）

| PR | 狀態 / Commit | 結論 | 證據與觸發條件 |
| --- | --- | --- | --- |
| #2217 | CLOSED（未合併，head `30b52ff`） | 略過 | 單一依賴 bump，已被 #2221 取代。 |
| #2218 | CLOSED（未合併，head `ea1f675`） | 略過 | dev 依賴 bump，已被 #2221 取代。 |
| #2219 | MERGED（`dd92f90`） | 略過 | 文件站依賴，見 commit 裁決。 |
| #2221 | MERGED（`a73eabb`） | 略過 | 上游 lockfile 整併，見 commit 裁決。 |
| #2222 | MERGED（`61d872c`） | 略過 | 獨立二進位安裝腳本，本 fork 無此檔，見 commit 裁決。 |
| #2223 | OPEN（head `24c3729`，82 檔 +11733/-1532） | 延後 | 把每個 skill 只寫一份到 `.agents/skills`，其餘工具目錄改放連結。堆在 #2213 之上、PR 描述自述為 2.0 major changeset 而保持 draft；新增 symlink 寫入路徑，與 ROADMAP 中期「重評 symlink 與 REMOVED／RENAMED 語意」及 update 重構兩列相衝，且 `init.ts`、`update.ts`、`tool-detection.ts` 都是上述分歧檔案。已讀完整 diff。重訪條件：啟動 update 重構，或維護者決定支援 symlink 目錄。 |
| #2224 | OPEN（head `2715111`，3 檔 +196/-0） | 略過 | 只新增 `docs-lab/team-trial/` 的團隊試用指南，無程式碼；本 fork 不維護上游文件站內容。已讀完整 diff。 |
| #2225 | MERGED（`579fcac`） | 略過 | 上游版本發布 1.17.0，見 commit 裁決。 |

### Issue 逐筆裁決（採用 0、略過 1）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2220 | CLOSED | 略過 | `irm .../install.ps1 \| iex` 在 Windows 11 抓不到 CPU 而丟例外，已由 #2222 修掉；本 fork 沒有這個安裝腳本，不適用。 |

### Monitored 查證

7 筆釘住項目（#2168、#2169、#2170、#2171、#2172、#2174、#2192）狀態與 commit head 與 baseline 完全一致，無漂移。此次新延後的 #2223 比照 11-08 的 #2198／#2213，不另外釘住，重訪條件已寫在上表。

### 水位

Commit 水位 `0fa4a97`→`579fcac5`（完整 hash 見 `tools/upstream_baseline.json`）；PR 水位 `#2213`→`#2225`；Issue 水位 `#2216`→`#2220`；日期 `2026-11-10`。`monitored` 維持 7 筆原釘住狀態。水位只表示已讀取並有結論，不表示延後項目已處理。

## 2026-11-10 追加：上游 issue #2226（cmd.exe 被偵測成 PowerShell）

`--strict` 在同日稍晚因新 issue 再次轉紅：上游 `main` 仍在 `579fcac`（commit 與 PR 水位不動），只多一筆 issue。

| Issue | 狀態 | 結論 | 證據與觸發條件 |
| --- | --- | --- | --- |
| [#2226](https://github.com/Fission-AI/OpenSpec/issues/2226) | OPEN，0 則留言，沒有關聯 PR | 已採用上游 #2229（2026-11-11 更新，見「2026-11-11：上游增量審查」；以下為當時的延後判斷） | 回報：Windows 上 `src/utils/shell-detection.ts` 把 `PSModulePath` 當成 PowerShell 的證據，但該變數是機器層級環境變數，cmd.exe 也有，所以 cmd.exe 下 `openspec completion install` 會誤改 PowerShell profile 並以 exit 0 結束。實查本 fork：`src/utils/shell-detection.ts` 第 103–109 行是同一段程式（`if (process.env.PSModulePath) return powershell`，在 `cmd.exe` 分支之前），缺陷成立。不在這輪修：回報者自己列的兩個方向（查父行程、找只有執行中的 PowerShell 才會加進 `PSModulePath` 的使用者路徑）都沒驗證過，且從 PowerShell 啟動的 cmd.exe 會繼承該路徑，沒有可靠訊號；沒有上游修正可移植，自己設計偵測方式屬行為變更，應等上游裁決再對齊。重訪條件：上游合併修正（移植並先紅後綠），或本 fork 有人回報在 cmd.exe 誤裝 profile。已列入 ROADMAP 中期表。 |

水位：Issue 水位 `#2220`→`#2226`；commit 與 PR 水位、日期不變；`monitored` 維持 7 筆。水位只表示已讀取並有結論，不表示延後項目已處理。

## 2026-11-11 追加：shell-detection 採用上游 #2229，fork 只多一項 `.exe` 比對

上游在 2026-11-10 合併 #2229（`5cd4f7f`），用另一種做法修掉同一個 #2226：Windows 上 `PSModulePath` 只在帶有使用者 Documents 底下的 `WindowsPowerShell\Modules`／`PowerShell\Modules`（且不在 Program Files）時才算 PowerShell，否則回報 `cmd.exe`。已知限制由上游自己寫明：從 PowerShell 啟動的 cmd.exe 會被當成 PowerShell。

取捨：同一個缺陷上游已有官方修法，fork 先前的「Windows 一律回 undefined」較保守但與上游分岔，所以撤掉，改為整份採用上游版本（`shell-detection.ts`、其測試、`openspec/specs/cli-completion/spec.md`、`.changeset/cmd-exe-not-powershell.md` 與上游一致）。`COMSPEC` 也維持上游行為（回報 `cmd.exe`），不再額外處理。

fork 額外保留的只有上游沒有的一項：`matchSupportedShell` 與未支援 shell 名稱的擷取，比對前以 `/` 或反斜線切路徑並去掉結尾 `.exe`（大小寫不敏感），讓 Git Bash 的 `SHELL=/bin/bash.exe` 與 Windows 路徑被認得；`bash-language-server.exe` 之類仍不算 shell。先寫紅燈測試（對上游實作跑，2 個失敗）再補。重訪條件：上游自己處理 `.exe` 時，刪掉這段並回到純上游。

## 2026-11-11 追加：command-removal 的產出紀錄（manifest）與邊界修補

獨立覆核對 `700a41a5`（部分採用上游 #2213）提出的問題，皆先紅後綠（`test/core/shared/command-removal.test.ts`、`test/core/init.test.ts`）：

| 問題 | 做法與理由 |
| --- | --- |
| 只與「今天的模板輸出」比對：升級後未改過的舊產出被當成已編輯，每次 update 重複警告 | `init`／`update` 寫入 command 檔時，把每個檔的 SHA-256（先去 BOM、CRLF 轉 LF，與比對一致）記到 `openspec/.generated-commands.json`（專案的 `openspec/` 狀態目錄，隨 repo 走；缺 `openspec/` 或寫入失敗一律靜默略過，不讓 update 失敗）。移除時「內容等於今天的產出」或「雜湊等於記錄」才刪，刪掉後移除該筆記錄；重新產生則覆蓋雜湊。manifest 壞掉當作空的，退回只比對現行模板。 |
| 沒有記錄的舊檔 | 維持保留（無從證明不是使用者的檔），警告改為「無法確認是否由 OpenSpec 產生（可能被改過、來自舊版 OpenSpec，或在專案之外）」，不再說 OpenSpec 沒產生過。沒有回溯補記：補記等於把現況當成產出，會把使用者改過的檔蓋章。 |
| 比對與 unlink 之間 TOCTOU | unlink 前再 `lstat`，size／mtimeMs 與讀取前不同或變成 symlink 就保留（reason `edited`）。這是縮窄而非消除：沒有原子的比對後刪除，lstat 與 unlink 之間的極短空檔仍可能遺失剛存的編輯。 |
| 父目錄逃逸讓整批中止 | 路徑解析移進每個 workflow 的 try，記為 `outside-project`（絕對路徑的全域 command 檔也屬此類）；解析時的檔案系統錯誤（EACCES 等有 errno code 者）記 `unverifiable`。 |
| 測試缺口 | 補不依賴 symlink 權限的 `..` 與絕對路徑逃逸、BOM 單獨、EISDIR（目錄佔位）測試。 |

未做：manifest 不提交到哪裡、是否加進 `.gitignore` 沒有硬規定；它是可重建的紀錄，丟失只會讓舊檔回到「保留並警告」。

## 2026-11-11：上游增量審查（commit 579fcac..a959be7、PR #2228–#2233、issue #2227–#2234）

`--strict` 在 11-11 因 2 個新 commit、4 個新 PR、4 個新 issue 轉紅。本 fork 與上游沒有共同祖先，所以 commit 以「內容」處理，不能直接 cherry-pick。

### Commit 逐筆裁決（採用 2）

| Commit | 結論 | 說明 |
| --- | --- | --- |
| `5cd4f7f` #2229 | 採用 | 見上一節。以 `git checkout upstream/main --` 取同一批檔，與上游逐位元相同，再疊 `.exe` 比對。 |
| `a959be7` #2228 | 部分採用 | 解析器部分移植：`parseTaskLines` 把接在任務後、沒有結束段落的行併進描述，尾端的 `\` 硬換行去掉，任務數不變（上游測試區塊原樣搬入 `test/utils/task-progress.test.ts`，7 個先紅後綠）。fork 的 `apply-instructions-tasks` 另補一個端對端測試。未移植：上游同 commit 的 `parseLocatedTaskLines`／`line` 欄位與 `docs-lab/reference` 兩處文字，因為 fork 的 `instructions.ts` 還沒有任務行號這個功能，文件也沒有對應句子；它們屬於先前未採用的行號功能，不在此拆出。 |

### PR 逐筆裁決（採用 2、略過 2）

| PR | 狀態 | 結論 | 說明 |
| --- | --- | --- | --- |
| #2228 | MERGED（`a959be7`） | 部分採用 | 見上表。 |
| #2229 | MERGED（`5cd4f7f`） | 採用 | 見上表。 |
| #2230 | OPEN（head `79cbe0d`，bot 產生的 release PR，改 `CHANGELOG.md`、`package.json`、刪兩個 changeset） | 略過 | 版本發布，fork 不發布（見 FORK.md 發布邊界）；其中兩個 changeset 的內容已隨 #2228／#2229 的移植進到 `.changeset/`。已讀完整 diff。 |
| #2233 | OPEN（head `7619b2b`，10 檔，只動 README 與 `docs-lab`／`docs`） | 略過 | 把社群 schema 與專案合成 `docs-lab/community/index.md`，改寫上游英文 README 的社群段；fork 的 `README.md` 是繁中主檔、`README.en.md` 才是上游版，且不維護上游文件站，已讀完整 diff。 |

### Issue 逐筆裁決（採用 0、略過 3、延後 1）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2227 | CLOSED | 已隨 #2228 採用 | 多行任務被截在第一行。 |
| #2231 | OPEN | 略過 | 申請把 rightcommit 加進上游 Community Showcase，是上游文件內容。 |
| #2232 | CLOSED／COMPLETED（由 #2223 關閉） | 已處理 | 回報的 `.agents/skills` → `.claude/skills` linked root 會讓 `openspec update` 反覆選不同 skill writer。fork 不採用 #2223 的單一 `.agents/skills` 安裝模式，改在 `src/core/shared-skill-target.ts` 以已驗證的實體 `realpath` 合併相同 root，並優先實體真實路徑對應的 owner；缺失、無法驗證或專案外 link 保留邏輯隔離，交由既有 project-artifact guard 拒絕。新增 Windows junction 紅燈與兩次 update 位元組穩定回歸；#2223 仍維持延後，待維護者決定 2.x 安裝方向。 |
| #2234 | OPEN | 略過 | 上游 CI 對純文件 PR 略過測試的提案；fork 的 CI 與必要檢查是自己的。 |

### 補充：`TASK_LINE_PATTERN` 照上游放寬，以及測試暫存目錄

- fork 的任務行偵測仍是舊窄版（只認 `-`／`*` 與 `[ ]`／`[x]`），所以 `1. [ ]`、`+ [ ]`、`[~]` 之類的未完成任務不計入，archive 會對有未完成工作的 change 顯示「Complete」。照上游 `a959be77` 的 `task-progress.ts` 移植整段說明與規則運算式（任何 CommonMark 清單記號、單一非空白標記一律算未完成、只有 `x`／`X` 算完成，並排除方括號後緊接小括號的連結項目），上游相關測試區塊（#1761 系列）整段搬入，先紅後綠（7 個失敗）。
- `b2ccf57f` 不慎把 `test/commands/spec.test.ts`、`validate.test.ts` 跑出來的 `test-spec-command-tmp/`、`test-validate-command-tmp/` 共 10 檔提交進來。已從版控移除、`.gitignore` 加 `test-*-command-tmp/`，並讓兩個測試改用 `os.tmpdir()` 底下的 `mkdtemp`，跑測試不再弄髒工作樹。

水位：commit `579fcac5`→`a959be77`；PR 水位 `#2225`→`#2233`；Issue 水位 `#2226`→`#2234`；日期 `2026-11-11`；`monitored` 維持 7 筆（`--strict` 回報無漂移）。水位只表示已讀取並有結論，不表示延後項目已處理。

## 2026-11-13：上游增量審查（commit a959be7..d12c281、PR #2237–#2241、issue #2236、#2239）

`--strict` 在 11-13 因 4 個新 commit、3 個新 PR、2 個新 issue 轉紅（11-09 那次紅燈的 #2217–#2219 已在 11-11 審查中收掉，該次 run 為舊結果）。本 fork 與上游沒有共同祖先，所以 commit 以「內容」處理，不 cherry-pick。

### Commit 逐筆裁決（採用 0、略過 3、延後 1）

| Commit | 結論 | 說明與觸發條件 |
| --- | --- | --- |
| `f636b47` #2237 | 略過 | 上游 CI 對純文件 PR 略過 CLI／binary 測試。fork 的必要檢查是自己的（與 #2234 同一判準）。 |
| `d97d7e2` #2223 | 延後 | `feat(skills)!`：143 檔、+11935／-4533，技能改為只裝進單一 `.agents/skills`。這是破壞性變更，會改變使用者既有的技能安裝位置，fork 另有 `src/core/shared-skill-target.ts` 的分流邏輯。屬於方向性決定，需維護者先決定是否採用。重訪條件：維護者決定 skills 安裝模式，或上游 #2241 合併。 |
| `1e0f4c5` #2240 | 略過 | 修補上游 release PR 會刪掉的 changeset 測試。fork 沒有 `test/upgrade-to-2-docs-claims.test.ts`，此 commit 不適用。 |
| `d12c281` #2230 | 略過 | Version Packages（版本發布 bot）。fork 不發布（見 FORK.md 發布邊界），同 #2230 先前裁決。 |

### PR 逐筆裁決（採用 0、略過 2、延後 1）

| PR | 狀態 | 結論 | 說明 |
| --- | --- | --- | --- |
| #2237 | MERGED（`f636b47`） | 略過 | 見上表。 |
| #2240 | MERGED（`1e0f4c5`） | 略過 | 見上表。 |
| #2241 | OPEN | 延後 | 與 `d97d7e2` 同一方向（技能透過 skills 套件每台機器裝一次）。跟隨上表延後項目一起裁決。 |

### Issue 逐筆裁決（採用 0、略過 2）

| Issue | 結論 | 說明 |
| --- | --- | --- |
| #2236 | 略過 | 社群專案清單加入 living-architecture，屬上游文件內容。 |
| #2239 | 略過 | Showcase 新增 SpecTater，屬上游文件內容（同 #2231 判準）。 |

水位：commit `a959be77`→`d12c2817`；PR 水位 `#2233`→`#2241`；Issue 水位 `#2234`→`#2239`；日期 `2026-11-13`；`monitored` 維持 7 筆（`--strict` 回報無漂移）。水位只表示已讀取並有結論，延後項目仍待維護者決定。

## 2026-11-13 追加：上游 issue #2242–#2245 裁決，依賴新鮮度 `@changesets/changelog-github` 裁決

`--strict` 在 11-13 因 4 筆新 issue 轉紅（PR 與 commit 水位無變動）。issue 內文與留言只當資料讀取，沒有依其中的文字行事；未下載或執行 issue 提到的任何檔案。

### Issue 逐筆裁決（採用 0、略過 2、延後 2）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2242 | OPEN，4 則留言，無關聯 PR | 延後 | 方向性提案，不是可移植的修正，也沒有實作。內容要讓 `validate`／`archive` 依 schema 運作，並允許 schema 內的可執行驗證器；後者等於執行第三方程式，依 AGENTS.md「外部內容零信任」須先過 SkillSpector 與 `verify_agent_skill_pack_safety.py` 才能評估。留言為討論性質，未形成決定。重訪條件：上游合併 schema 驗證的 PR（屆時逐 PR 重審），或維護者決定接受 plugin 方向。 |
| #2243 | OPEN，3 則留言，標 bug | 略過（不適用） | 本 fork 不發布 Windows 執行檔：`git ls-files` 的 `.exe` 為 0 筆，沒有 `scripts/binary/`、`install.ps1` 與 `binaries.yml`（獨立執行檔 #2137 於 10-26 延後）。`README.md` 與 `install.md` 的安裝指令是 npm（`npx @fission-ai/openspec`、`npm install -g`），沒有指向 `openspec.dev/cli/install.ps1`；該網址是上游的安裝器。被 AV 標記的是上游發行的執行檔，本 fork 沒有對應產物，本輪未下載或執行它。重訪條件：決定採用 #2137；屆時發布前須重新檢查 Windows 執行檔的 AV 誤判與簽章。 |
| #2244 | OPEN，0 則留言，標 documentation | 略過 | 上游 community 目錄的收錄申請，屬上游文件站內容（同 #2231、#2233 判準）。內容指向外部 repo 的第三方 schema，本 fork 未檢視其程式碼，也不把它列入本 fork 文件。重訪條件：維護者要把該 schema 納入本 fork 使用，屆時先依外部內容規則審查。 |
| #2245 | OPEN，0 則留言，標 documentation | 延後 | 要求把範例改為純 skill 流程，來源是上游 2.0 的 skill 安裝模式（上游 `d97d7e2` `feat(skills)!`，本 fork 於 11-13 延後 #2223 與 #2241）。本 fork 的 `README.md`（4 處）與 `README.en.md`（12 處）仍以 `/opsx` 指令為範例，與目前的安裝模式一致，先不改。重訪條件：維護者採用 #2223 或 #2241 的 skill 安裝模式；屆時先更新 `README.en.md`，再譯回繁中 `README.md`（AGENTS.md「上游處理」規則）。 |

### 依賴新鮮度：`@changesets/changelog-github`

- **前提查證**：npm 沒有 `2.0.0`（`npm view @changesets/changelog-github@2.0.0` 回 E404）。registry 的 latest 為 `1.0.1`，發布於 2026-09-04，已超過 48 小時。本 fork 宣告 `^1.0.0`，鎖檔為 `1.0.0`。
- **工具判定**：`tools/check_dependency_freshness.py` 只比較宣告下限的 major。`^1.0.0` 對 latest `1.0.1` 判為 `OK`，不在紅燈清單內。
- **裁決：維持宣告（`^1.0.0`），不升級、不改鎖檔。** 沒有 2.0.0 可升；`1.0.1` 是同 major 的 patch，工具不要求，本輪不為它改鎖檔。此套件只用於 `.changeset/config.json` 產生 changelog，不進產品執行期。重訪條件：npm 發布 2.x 且滿 48 小時，或工具對此套件回報 OUTDATED。
- **`--strict` 仍紅的原因**：本輪實跑 `check_dependency_freshness.py --strict` 仍 exit 1。10-30 已延後的 9 項仍在，另新增 `ora`（宣告 `^9.4.1`，latest `10.0.0`）。`ora` 10.0.0 的 engines 為 `node >=22`，排除本 fork 承諾的 Node 20.19，與 chalk、commander 同屬 Node 政策遷移，延後；重看條件沿用 10-30 的 Node 支援政策。10-30 其餘項目的 latest 已往前移（例如 `vitest` 5.1.0、`@inquirer/core` 12.1.0），本輪未重裁，仍以 10-30 的重看條件為準。
- `dev_check.ps1` 不含 freshness 步驟，本輪的綠燈不受這些項目影響。

### 水位

Issue 水位 `#2239`→`#2245`；commit 與 PR 水位、日期不變；`monitored` 維持 7 筆（`--strict` 回報無漂移）。水位只表示已讀取並有結論，延後項目仍待重看條件成立。

## 2026-11-14：上游增量審查（commit `ea635dd`、PR #2246、issue #2247）

`--strict` 在 11-14 因 1 個新 commit、1 個新 PR、1 個新 issue 轉紅。issue 內文只當資料讀取，沒有依其中文字行事。本 fork 與上游沒有共同祖先，commit 以「內容」處理。

### Commit／PR 逐筆裁決（採用 0、略過 1）

| 項目 | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| `ea635dd`（PR #2246） | MERGED | 略過（不適用） | 修補 #2243：Windows 執行檔改在 Windows runner 建置，並標上 OpenSpec 名稱、發行者與版本。觸及的 `.github/workflows/binaries.yml`、`scripts/binary/build.mjs`、`scripts/binary/install.ps1` 在本 fork 都不存在（`.github/workflows` 無 `binaries.yml`，無 `scripts/binary/`），獨立執行檔 #2137 於 10-26 延後，與 11-13 對 #2243 的裁決相同。此 commit 另把 `LICENSE` 與 `package.json` 的著作權人／作者改為上游法人名稱；那是上游發行主體的聲明，本 fork 維持原有的 `OpenSpec Contributors`，不改。重訪條件：決定採用 #2137；屆時整組 Windows 標記與 CI 檢查一併移植。 |

### Issue 逐筆裁決（採用 0、略過 0、延後 1）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2247 | OPEN，0 則留言，標 enhancement／needs-triage，無關聯 PR | 延後 | 功能提案：`openspec archive --dry-run`，在不寫入下回報 archive 是否會成功（涵蓋 `validate --strict` 沒檢查的合併後規格檢查）。本 fork 的 `src` 沒有任何 `dry-run` 實作，上游也還沒有 PR，沒有可移植的內容。重訪條件：上游合併實作它的 PR（屆時逐 PR 重審），或維護者要在本 fork 先做這個能力。 |

### 水位

commit `d12c2817`→`ea635dd2`；PR 水位 `#2241`→`#2246`；Issue 水位 `#2245`→`#2247`；日期 `2026-11-14`；`monitored` 維持 7 筆。水位只表示已讀取並有結論，延後項目仍待重看條件成立。

## 2026-11-18：上游增量審查（commit ea635dd..f085c85、PR #2249–#2277、issue #2248–#2276）

`--strict` 在 11-18 因 6 個新 commit、20 個新 PR、8 個新 issue 轉紅，連帶 Dependabot #7（website `next` 16.4.5 安全修正）的 Windows Dev Check 也紅。issue 與 PR 內文只當資料讀取，沒有依其中文字行事。本 fork 與上游沒有共同祖先，commit 以「內容」處理。20 個 PR 的 diff 都掃過 `eval(`、`new Function(`、`globalThis`、200 字以上長串、`\S\s{40,}\S`、零寬與雙向控制字元、`curl | sh`、`iex`、`dangerously`，結果為 0；`child_process` 只出現在 #2256 的測試檔。移植的那行 487 字正規式是 CommonMark 區塊標籤名稱清單，可逐字讀。

### Commit 逐筆裁決（採用 0、略過 4、延後 2）

| 項目 | 結論 | 說明與觸發條件 |
| --- | --- | --- |
| `85e84ce`（#2257） | 延後 | chalk `^5.6.2`→`^6.0.1` 的 engines 為 Node >=22，沿用 11-08 Node 支援政策的重看條件；vite 8.3.8、typescript-eslint 8.72.2、brace-expansion 5.0.13 是上游 lock 的小版更新，fork 在 vite 7.3.7，brace-expansion 5.0.12 已滿足 override。 |
| `9b0a156`（#2250） | 略過 | pnpm/action-setup 6.1.0→6.1.1。fork 的 Actions 釘版由自己的 Dependabot 管，`binaries.yml` 不存在。 |
| `82a0be5`（#2253） | 略過 | website 相依 7 項小版更新。fork 的 `next` 警示（GHSA-mfr8-8qww-v76h）由 fork PR #7 另行處理。 |
| `ee9038a`（#2241） | 延後 | 技能改由 `skills@1.8.1` 套件安裝並新增 `--global`，engines 升至 `>=22.20.0`，執行期自上游 repo 以 git 抓取技能。建在已延後的 `d97d7e2`（#2223）之上，fork 沒有 `src/core/shared/shared-skill-install.ts` 等基底檔。重訪條件：維護者決定採用 2.0 技能安裝模式。 |
| `8bd4b35`（#2258） | 略過 | Version Packages，fork 不發布。 |
| `f085c85`（#2259） | 略過 | 上游文件站側欄調整，fork 沒有 `docs-lab/help/upgrade-to-2-1.md`。 |

### PR 逐筆裁決（採用 2、略過 13、延後 5）

| PR | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2249 | CLOSED | 略過 | brace-expansion 5.0.13，被 #2257 取代。 |
| #2250 | MERGED（`9b0a156`） | 略過 | 見上表。 |
| #2251 | CLOSED | 略過 | 開發相依 2 項，被 #2257 取代。 |
| #2252 | CLOSED | 略過 | chalk 6.0.1，被 #2257 取代。 |
| #2253 | MERGED（`82a0be5`） | 略過 | 見上表。 |
| #2256 | MERGED 進 `claude/global-skills-install`（非 main） | 延後 | update 時詢問是否改用全域技能，內容已併入 `ee9038a`，跟隨上表延後項目一起裁決。 |
| #2257 | MERGED（`85e84ce`） | 延後 | 見上表。 |
| #2258 | MERGED（`8bd4b35`） | 略過 | 見上表。 |
| #2259 | MERGED（`f085c85`） | 略過 | 見上表。 |
| #2261 | CLOSED | 略過 | router skill 初版，被 #2262 取代。 |
| #2262 | OPEN（head `d7127a5`，57 檔 +629/-225） | 延後 | 新增 router skill 並改寫各 skill 文字，建在 2.x 技能模式之上。重訪條件：維護者採用 2.0 技能安裝模式，或上游合併後逐 PR 重審。 |
| #2263 | OPEN（head `078f8be`，2 檔 +50/-0） | 略過 | 只動上游文件站的 stores／worktrees 說明，無程式碼。 |
| #2264 | OPEN（head `a80f655`，5 檔 +76/-8） | 延後 | Homebrew／Nix 安裝不再被建議 `npm install -g`。fork 的 `src/core/version-check.ts` 沒有這兩種判別，但 fork 不經 Homebrew 發布，`src/commands/install-standalone.ts` 也不存在；未重現。已釘入 `monitored`。重訪條件：上游合併，屆時只移植 `version-check.ts` 部分。 |
| #2265 | OPEN（head `7597cf6`，3 檔 +135/-9） | 略過（不適用） | MODIFIED 需求超過長度時在 strict 警告。前提是 #1976 的 delta 長度警告，本 fork 未採用：實測 600 字的 MODIFIED 與 ADDED 在 `Validator(true)` 都通過，archive 也成功。重訪條件：決定採用 #1976。 |
| #2266 | OPEN（head `bd8a20c`，3 檔 +136/-9） | 採用 | 修補 #2211。fork 實測重現：`retire_capabilities` 下，換行後以 `<args>` 開頭的需求句或情境行被當成未說明內容而拒絕（3 種寫法皆 exit 1）。移植 `src/core/specs-apply.ts` 的修正與上游 7 個測試；真正的 HTML 區塊（`<div>`、註解、獨立標籤、`<details>`）仍會拒絕。已釘入 `monitored`。 |
| #2267 | OPEN（head `820ef1d`，3 檔 +15/-3） | 採用 | 修補 #2260。fork 的 `buildSpecSkeleton` 在 `## Purpose` 後沒有空行（MD022）。移植一行修正與 2 個測試斷言；上游第 3 個斷言對應的測試本 fork 沒有，不搬。已釘入 `monitored`。 |
| #2269 | OPEN（head `2dbe213`，5 檔 +133/-3） | 略過（不適用） | update 找出 `npx skills` 裝進專案的技能。fork 沒有 skills 套件與其 lock 檔的任何處理。重訪條件同 `ee9038a`。 |
| #2273 | OPEN（head `3f3b43a`，4 檔 +288/-2） | 略過（不適用） | 修補 #2272／#2255。fork 沒有「Text above the first `## ` section」警告：實測開頭帶 frontmatter 的 delta 在 strict 回 valid、0 則 issue。重訪條件：採用上游的 unapplied-content 檢查。 |
| #2274 | OPEN（head `a14adf1`，36 檔 +491/-207） | 略過（不適用） | 修補 #2271（2.1.0 的 continue skill 少了交接語句）。fork 的 `src/core/templates/workflows/continue-change.ts` 仍有交接語句，缺陷不存在。 |
| #2277 | OPEN（head `e6ee4af`，6 檔 +81/-18） | 延後 | 修補 #2276。缺陷在 fork 存在：`skills/openspec-archive-change/SKILL.md` 與 `archive-change.ts` 都在步驟 4 同步主規格、步驟 5 才檢查封存目標。上游 diff 套不上 fork 已分岔的範本，還需重算 3 個 parity hash，且 PR 尚未合併。已釘入 `monitored`。重訪條件：上游合併或 head 變動；屆時以 fork 的範本文字重寫。 |

### Issue 逐筆裁決（採用 1、略過 4、延後 3）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2248 | OPEN，標 enhancement | 延後 | 提案讓 MODIFIED 能改名或刪除情境（`**DELETED**` 關鍵字），沒有關聯 PR。重訪條件：上游合併實作它的 PR。 |
| #2254 | CLOSED（completed） | 略過 | `view`／`list` 的 `--worktrees` 提案，已關閉，本視窗內沒有合併的實作；相關只有文件 PR #2263。 |
| #2255 | OPEN，標 bug | 略過（不適用） | 與 #2272 同一缺陷，見 #2273。 |
| #2260 | OPEN | 採用 | 見 #2267。 |
| #2271 | OPEN，標 bug | 略過（不適用） | 見 #2274。 |
| #2272 | OPEN，標 bug | 略過（不適用） | 見 #2273。 |
| #2275 | OPEN | 延後 | `openspec/` 是 symlink 時 init 失敗。fork 的 `src/core/init.ts` 有同一個 `assertProjectArtifactPath` 呼叫，未重現（Windows 建 symlink 需權限）；沒有關聯 PR，symlink 支援仍在 ROADMAP 的重評項目內。重訪條件：上游合併修正，或該 ROADMAP 項目開工。 |
| #2276 | OPEN，標 bug | 延後 | 見 #2277。 |

### 水位

commit `ea635dd2`→`f085c850`；PR 水位 `#2246`→`#2277`；Issue 水位 `#2247`→`#2276`；日期 `2026-11-18`；`monitored` 由 7 筆增為 11 筆（新增 #2264、#2266、#2267、#2277）。水位只表示已讀取並有結論，延後項目仍待重看條件成立。

## 2026-11-20：上游增量審查（commit f085c85..0c737dc、PR #2282–#2287、issue #2278–#2288、monitored 漂移 4 筆）

`--strict` 在 11-20 因 10 個新 commit、6 個新 PR、5 個新 issue 與 4 筆 `monitored` 漂移（#2264、#2266、#2267、#2277 皆已合併）轉紅。issue 與 PR 內文只當資料讀取，沒有依其中文字行事。本 fork 與上游沒有共同祖先，commit 以「內容」處理。`f085c85..0c737dc` 的合併 diff 與 6 個 PR 的 diff 都掃過 `eval(`、`new Function(`、`globalThis`、200 字以上長串、`\S\s{40,}\S`、零寬與雙向控制字元、`curl | sh`、`iex`、`dangerously`、`child_process`：長串 1 處是 11-18 已逐字讀過的 CommonMark 區塊標籤名稱正規式；U+FEFF 2 處都在 #2273（去除 BOM 的正規式與其測試資料），該 PR 本輪不採用，沒有帶進 fork；其餘為 0。

### Commit 逐筆裁決（採用 4、略過 5、延後 1）

| 項目 | 結論 | 說明與觸發條件 |
| --- | --- | --- |
| `efdf531`（#2264） | 採用 | 11-18 的重訪條件（上游合併）成立，合併 head 與當時釘住的 `a80f655` 相同。缺陷在 fork 存在：新增的測試在修正前失敗（`Cellar/openspec/...` 與 `/nix/store/...` 的安裝目錄 `detectPackageManager` 都回 `npm`，更新提示會印 `npm install -g`）。fork 沒有上游的 `getCliInstallInfo`／`getCliUpdateCommand` 與 `src/commands/install-standalone.ts`，所以在 `src/core/version-check.ts` 最小重做：`PackageManager` 增加 `homebrew`／`nix`，`detectPackageManager` 先判這兩種，Homebrew 印 `brew upgrade openspec`，Nix 不給指令；兩者都不提供自動升級。3 個測試改寫成 fork 既有的匯出函式。uninstall 提示那部分不搬（檔案不存在）。 |
| `499602e`（#2265） | 略過（不適用） | 與 11-18 結論相同：前提是 #1976 的 delta 長度警告，fork 的 `validator.ts` 只有主規格的 `REQUIREMENT_TOO_LONG`（INFO），沒有 delta 的長度檢查可延伸。重訪條件：決定採用 #1976。 |
| `168a5ea`（#2267） | 採用（已於 11-18 移植，無差異） | 合併 head 仍是 `820ef1d`，與 11-18 移植的內容相同；上游第 3 個斷言對應的測試 fork 仍沒有。不需再動。 |
| `a1213fc`（#2266） | 採用（補移植差異） | 合併 head 由 `bd8a20c` 變為 `53f24a5`，上游改成「只看該行本身」判斷 raw HTML（`mayBeRawHtml`／`interruptsParagraph`），不再依賴段落是否開啟。把合併版多出的 21 個測試案例搬進 fork 後，11-18 的移植有 17 個失敗：獨立成行的標籤（例如分隔線、引用、縮排程式碼或已結束段落的 bullet 之後的 `<escrow-note>`）被當成接續上一句，退役時會連同規格一起刪掉而不提示。已把 `src/core/specs-apply.ts` 換成合併版的寫法，`test/core/archive.test.ts` 補上 4 個放行案例與 17 個拒絕案例。 |
| `e0fdff3`（#2273） | 略過（不適用） | 與 11-18 結論相同：fork 的 `src` 沒有「Text above the first `## ` section」檢查（`grep` 0 筆），開頭 frontmatter 不會被誤報。重訪條件：採用上游的 unapplied-content 檢查；屆時連同去除 BOM 的那行一起逐字審。 |
| `e6539de`（#2277） | 採用 | 11-18 的重訪條件（上游合併）成立，合併 head 為 `a1444d6`（比當時多一次「sync 寫入前再查一次」）。缺陷在 fork 存在：上游的 `archive-existing-target.test.ts` 搬進來後 3 個測試全失敗。上游新增的段落用的 `<planningHome.changesDir>`、`changeRoot`、`<target-name>` 在 fork 範本裡都有，所以把這三段文字插進 fork 自己的步驟 4／5（skill 與 command 兩份），錯誤輸出的第 3 個選項改成「改名後重新封存」；fork 步驟 4 其餘已分岔的文字不動。`pnpm generate:skills` 重產 `skills/openspec-archive-change/SKILL.md`，`scripts/regen-parity-hashes.mjs` 重算 3 個 parity hash，`openspec/specs/opsx-archive-skill/spec.md` 的對應情境同步改寫。 |
| `ad0579d`（#2274） | 略過（不適用） | 與 11-18 結論相同：fork 的 `continue-change.ts` 仍有交接到 `/opsx:apply` 的語句，缺陷不存在。 |
| `4ff226b`（#2283） | 延後 | 修補 #2281：技能改從 npm 套件內安裝，不再 `git clone`。改的是 `src/core/skill-installer.ts`，fork 沒有這個檔，也沒有採用 `ee9038a`（#2241）的 skills 套件安裝模式；fork 的 init 仍由內建範本產生技能，不需網路。重訪條件：維護者決定採用 2.0 技能安裝模式；屆時直接採用這個離線版本，不經過 clone 版。 |
| `a0993e9`（#2269） | 略過（不適用） | update 依 `skills-lock.json` 找出 `npx skills` 裝進專案的技能。fork 的 `src/core/shared-skill-target.ts` 沒有上游掛入的 `readSkillToolList`／`inferPreListTool`，也沒有 lock 檔的任何處理。重訪條件同 `4ff226b`。 |
| `0c737dc`（#2284） | 略過 | Version Packages，fork 不發布。 |

### `monitored` 漂移重判（4 筆）

| PR | 11-18 釘住 | 現況 | 結論 |
| --- | --- | --- | --- |
| #2264 | `a80f655`／open | `a80f655`／MERGED（`efdf531`） | 延後改為採用，見上表。 |
| #2266 | `bd8a20c`／open | `53f24a5`／MERGED（`a1213fc`） | 維持採用，補移植 head 變動的差異，見上表。 |
| #2267 | `820ef1d`／open | `820ef1d`／MERGED（`168a5ea`） | 維持採用，無差異。 |
| #2277 | `e6ee4af`／open | `a1444d6`／MERGED（`e6539de`） | 延後改為採用，見上表。 |

未釘入 `monitored` 的 #2262（11-18 延後）head 由 `d7127a5` 變為 `c7051fb`（58 檔 +782/-225），仍是 OPEN，結論不變。

### PR 逐筆裁決（採用 0、略過 4、延後 2）

| PR | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2282 | CLOSED（head `2ee9f5f`，3 檔 +26/-4） | 略過 | 只動上游文件站（`docs-lab/reference/`）對 schema `artifact` 欄位的說明，未合併，無程式碼。 |
| #2283 | MERGED（`4ff226b`） | 延後 | 見上表。 |
| #2284 | MERGED（`0c737dc`） | 略過 | 見上表。 |
| #2285 | CLOSED（head `b9b2b51`，4 檔 +6/-4） | 略過 | 上游文件站對離線安裝的說明，未合併；所述檔案 `docs-lab/help/upgrade-to-2*.md` fork 沒有。 |
| #2286 | CLOSED（head `7ac223d`，3 檔 +28/-4） | 略過 | 上游文件站對 `npx skills` 安裝的說明，未合併，無程式碼。 |
| #2287 | OPEN（head `c793acf`，42 檔 +701/-93） | 延後 | router skill 與 references 格式，與 #2262 同一條線，建在 2.x 技能模式之上。重訪條件：維護者採用 2.0 技能安裝模式，或上游合併後逐 PR 重審。 |

### Issue 逐筆裁決（採用 0、略過 3、延後 2）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2278 | CLOSED（not planned），無內文 | 略過 | 標題自述為誤送的回饋。 |
| #2279 | CLOSED，無內文 | 略過 | 同上。 |
| #2280 | OPEN，標 enhancement／needs-triage，0 則留言 | 延後 | 提案加一層 wrapper 把 CLI 版本綁在 repo 上，避免工具與已提交技能的版本漂移。沒有關聯 PR。重訪條件：上游合併實作它的 PR。 |
| #2281 | CLOSED（completed），2 則留言 | 略過（不適用） | 2.1.0 的 init 需要網路（技能改用 `git clone`）。fork 沒有採用那個安裝模式，init 不連網；見 `4ff226b`。 |
| #2288 | OPEN，0 則留言 | 延後 | 探索性提案：讓不同關注面（產品、UX、技術設計）可以分開規劃。沒有關聯 PR，也沒有可移植的內容。重訪條件：上游合併實作它的 PR。 |

11-18 延後的 issue #2276 隨 #2277 的採用結案；#2264 對應的上游 issue 是 #2186。

### 水位

commit `f085c850`→`0c737dc1`；PR 水位 `#2277`→`#2287`；Issue 水位 `#2276`→`#2288`；日期 `2026-11-20`；`monitored` 維持 11 筆，#2264、#2266、#2267、#2277 重釘為合併時的 head 與 `closed`。水位只表示已讀取並有結論，延後項目仍待重看條件成立。

## 2026-11-20：關閉 Dependabot 告警 #33（minimatch GHSA-g3hv-75wg-m249），glob 升 14

### 為什麼現在做

2026-11-02 延後上游 PR #2192 時寫下的觸發條件是「本 fork 出現 minimatch 的 Dependabot 告警」。SanHsien/OpenSpec 現有開啟中的告警 #33（minimatch <11.0.1，globParts 放大 DoS），觸發條件成立。Dependabot 回報 `security_update_not_possible`：`minimatch` 只經 `glob@13`（執行期）與 eslint／`@eslint/config-array`／`@typescript-eslint` 的 `^10.x` 引入，10.x 最新版 10.2.6 仍受影響，沒有單獨可升的路徑。Dependabot PR #8（glob 13→14）的 CI 失敗，原因見下。11-02 擔心的「跨 major override 讓 eslint 系列用到範圍外的 minimatch」已實測：lint 通過。

### 變更

| 檔案 | 變更 |
| --- | --- |
| `package.json` | `glob` `^13.0.6`→`^14.0.2`；新增直接依賴 `minimatch` `^11.0.1`（程式直接呼叫 `braceExpand`，見下） |
| `pnpm-workspace.yaml` | overrides 新增 `minimatch@<11.0.1: '>=11.0.1 <12'`（overrides 仍只在此處宣告） |
| `pnpm-lock.yaml` | 重產：`glob@14.0.6`、`minimatch@11.0.9`、`path-scurry@3.0.0`，新增 `@isaacs/nonrecursive-glob-match@1.1.0`；`pnpm why minimatch` 只剩 11.0.9 一版 |
| `src/core/artifact-graph/outputs.ts` | 以 `minimatch` 的 `braceExpand` 自行展開 brace，取代讀 `new Glob(...).patterns` |
| `.changeset/glob-14-minimatch-11.md`、`ROADMAP.md` | patch changeset；刪除已完成的「重評 minimatch override」列 |

glob 與 minimatch 必須同步升：舊 glob 搭配 minimatch 11 會讓萬用字元靜默回空（agent-desktop ADR-010 的實例），所以不單獨加 override。glob 14 的 engines 為 `18 || 20 || >=22`，不排除 Node 20.19，不違反 11-08 的 Node 政策；上方「依賴新鮮度」表中 `glob` 一列的重看條件（安排 confinement 相容驗證）由本節完成。

### 測試失敗的根因

`resolveArtifactOutputs` 原本以 `new Glob('artifact:' + 編碼後的 pattern, { braceExpandMax })` 取 `expansion.patterns`，每個元素對應一個 brace alternative，再逐一驗證（絕對路徑、`..`、專案外）後才做目錄 matching。minimatch 11 的 `preprocess` 把 alternatives 折成單一 extglob，`{safe,../x}/**/*.md` 的 `patterns` 只剩一筆 `@(artifact:safe…|artifact:..…)`（實測 `patterns.length` 為 1，而 `Minimatch#globSet` 仍是 2 筆）。逐筆驗證因此看到的是「前綴＋`|`＋後綴＋`)`」的合併字串：`..` 片段判斷落空，錯誤訊息從「must be relative without ..」變成「outside the allowed directory」，safe alternatives 的比對也失敗，共 4 個測試紅燈。邊界本身仍擋得住，但驗證點錯位，等於把安全性押在後面一道檢查上。API 沒有被移除，是 `Glob#patterns` 的語意從「展開後的每個 alternative」變成「優化後的 pattern」。

修法是不再讓 Glob 代為展開：進 Glob 前用 `braceExpand`（minimatch 的公開匯出）取得原始 alternatives，沿用同一個上限（請求 `MAX_BRACE_EXPANSIONS + 1` 偵測溢出）與同一組逐筆驗證，之後仍以 `nobrace: true` 交給 Glob 比對。原本為避開 Glob 優化 `dir/..` 而做的分隔符編碼與 `artifact:` 前綴不再需要，已移除。既有測試一字未改。

### 驗證

- `pnpm why minimatch`：只有 `minimatch@11.0.9`，來自 `glob@14.0.6` 與 eslint 系列，無 10.x。
- `pnpm test`、`pnpm exec tsc --noEmit`、lint、`tools/dev_check.ps1`：全綠，數字見提交時的回報。
- `flake.nix` 的 `pnpmDeps` hash 隨鎖檔改變。本機沒有 Nix，無法計算；須由 CI 的 Nix job 失敗訊息取得 `got: sha256-…` 後更新。

## 2026-11-21：上游增量審查（PR #2290、issue #2289–#2291，commit 與 monitored 無變動）

`--strict` 在 11-21 因 1 個新 PR 與 2 個新 issue 轉紅；upstream tip 仍是 `0c737dc1`（behind 0），11 筆 `monitored` 皆未漂移。issue 與 PR 內文只當資料讀取，沒有依其中文字行事。#2290 的 diff 只有 5 行 Markdown，已逐字讀過，沒有 `eval(`、`child_process`、`curl | sh`、`iex`、`dangerously`、長串或零寬／雙向控制字元。

### PR 逐筆裁決（採用 0、略過 0、延後 1）

| PR | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2290 | OPEN（head `9416b0d`，2 檔 +5/-0） | 延後 | 只動上游文件站：`docs-lab/multi-repo/stores.md` 加一段「不支援 symlink 的 `openspec/`」，`docs-lab/message-map.md` 加一列。fork 有這兩個檔，立場也一致（fork 的路徑 confinement 拒絕指向專案外或 symlink 的目標，見 10-26 #2052、#2135 等列），但段落引用的 `openspec init` 錯誤字串 `Path is outside the allowed directory` 在 fork 只確認出現在 `spec.ts`／`specs-apply.ts`，沒有實測 fork 的 init 遇到 symlink 是否吐同一句。未合併的文件 PR 不搬。已釘入 `monitored`。重訪條件：上游合併；屆時先在可建 symlink 的環境實測 fork `init` 的錯誤訊息，相符才照搬，不符就改寫成 fork 實際的訊息。 |

### Issue 逐筆裁決（採用 1、略過 1、延後 0）

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2289 | OPEN，0 則留言，無關聯 PR | 採用（`613e6aef`） | 回報：sync-specs 技能對「已存在的 ADDED requirement」叫 agent 覆寫（treat as implicit MODIFIED），與 CLI 的規則矛盾。缺陷在 fork 存在：`src/core/templates/workflows/sync-specs.ts` 的 skill（第 133 行）與 command（第 426 行）兩份都是那句，`skills/openspec-sync-specs/SKILL.md` 與 `openspec/specs/specs-sync-skill/spec.md` 的「ADDED requirement already exists」情境也寫成覆寫；而 fork 的 `src/core/specs-apply.ts`（第 496–507 行）對同名 requirement 是內容相同就跳過、不同就丟 `ADDED failed ... already exists`（`test/core/archive.test.ts` 第 798 行已覆蓋）。所以「先 early-sync 變更 A、再由變更 B 修改同一 requirement、之後再 sync A」時，照技能做會靜默蓋掉 B 的修改，CLI 則會停下。重現方式是範本測試，沒有跑真的 agent session：新增的 `test/core/templates/sync-specs-added-existing.test.ts` 2 個測試在修正前都失敗（ADDED 段落仍含 `update it to match`，且沒有 no-op／conflict 規則）。修法照 issue 建議並對齊 fork 用語：內容相同 → 不動（重複 sync 為 no-op）；內容不同 → 不覆寫，停止該 capability 的 sync、回報衝突請使用者處理。兩份範本同改，`pnpm build` 後重產 skill 與 parity hash，spec 情境拆成 no-op 與 conflict 兩個，changeset 加一行。上游尚未修；重訪條件：上游合併修正 PR 時比對用語，語意不同就重審。 |
| #2291 | OPEN，0 則留言 | 略過 | 請上游在 `docs/customization.md` 的 Community Schemas 表加一列 `code-migration`（第三方 repo，schema 內附一支會被 artifact 指示執行的 `scripts/migration_gate.mjs`）。fork 不代為收錄第三方 schema；這張表是上游的社群目錄，fork 只跟上游已合併的內容，而且新增會讓 agent 執行外部腳本的推薦屬於要先過第三方技能審查的範圍。重訪條件：上游把這列合併進 `docs/customization.md`，屆時以文件同步處理、不安裝也不執行該 schema。 |

### 水位

commit 維持 `0c737dc1`；PR 水位 `#2287`→`#2290`；Issue 水位 `#2288`→`#2291`；日期 `2026-11-21`；`monitored` 由 11 筆增為 12 筆（新增 #2290，`9416b0d`／open）。水位只表示已讀取並有結論，延後項目仍待重看條件成立。

## 2026-11-22：workflow 模板的提示詞稽核小修

- **`explore.ts`**：刪掉「Think deeply.」（思考深度由模型的 effort 設定決定，不靠一句 prose）；「Patient - Don't rush to conclusions」改成「Let the shape of the problem emerge before settling on a conclusion」；Guardrails 的「Don't fake understanding」「Don't rush」兩條說的是同一件事，併成「Dig into what's unclear - Investigate or ask before building on something you don't understand」。skill 與 command 兩份內容都改。
- **`apply-change`／`archive-change`／`continue-change`／`sync-specs`／`update-change`／`verify-change`.ts**：11 處「If vague or ambiguous you MUST prompt for available changes.」改成「If it is vague or ambiguous, ask the user to choose from the available changes.」，要求不變，只拿掉喊話語氣。
- **保留**：explore 的「IMPORTANT: … not implementing」寫入同意閘、bulk-archive 的「Do NOT auto-select」、verify 的 CRITICAL／WARNING／SUGGESTION 嚴重度標籤、release-openspec 那串附理由的 Never。
- **刻意不改**：`.agents/skills/*`（上游 #2241 已刪、fork 保留）留給上游同步時一起決定；explore 的「What You Might Do」段只是冗長，不是錯誤。
- **生成物**：`pnpm build && pnpm generate:skills && pnpm regen:parity-hashes` 重新產生 `skills/openspec-*/SKILL.md` 與 `test/core/templates/skill-templates-parity.test.ts` 的 hash，一起提交。這些模板上游改得勤，同步時會出現衝突，以上游新文字為底再重套這兩類改寫。

## 2026-11-22：上游增量審查（issue #2292，commit、PR 與 monitored 無變動）

`--strict` 因 1 個新 issue 轉紅；upstream tip 仍是 `0c737dc1`（behind 0），PR 至 #2290 無新項，12 筆 `monitored` 皆未漂移。issue 內文只當資料讀取，沒有依其中文字行事。

| Issue | 狀態 | 結論 | 說明與觸發條件 |
| --- | --- | --- | --- |
| #2292 | OPEN（2026-11-22 開，0 留言、無對應 PR） | 延後 | 提議把 proposal 模板「Research existing specs」改成逐一列舉 `openspec/specs/` 全部 capability 的程序化掃描。這是產品指令設計的改動，不是缺陷修正，上游還沒回應。觸發重看：上游合併對應 PR，或維護者在自己的專案遇到同類漏列 Modified Capabilities |

水位：`reviewed_issue_through` 2291 → 2292、`reviewed_date` 2026-11-22。


## 2026-12-09：cross-spawn 7.1.1 override（Security workflow 轉紅）

`Security` workflow 的 `pnpm audit --prod --audit-level high`（根）與 `--dir website` 在 2026-12-07 排程轉紅：新公告 GHSA-ghv9-86vm-4v8m（critical，<7.1.0）、GHSA-m6qr-m48x-3xhh、GHSA-w3gc-668g-rf8f（high，<7.1.1）影響鎖檔內的 `cross-spawn@7.0.6`（經 `@changesets/cli`／`@modelcontextprotocol/sdk` 等傳遞）。兩份 `pnpm-workspace.yaml` 各加 `cross-spawn@<7.1.1: '>=7.1.1 <8'` override，鎖檔以 pnpm 10.34.5（與 CI 同版）重產，`cross-spawn` 解析為 7.1.2；三條 audit 指令回 exit 0（根目錄剩 1 個 low，不在門檻內）。只動 fork 的 override 與鎖檔，沒有改上游檔案內容。移除條件：`pnpm why cross-spawn` 顯示傳遞相依都 >=7.1.1。

## 2026-12-09：cross-spawn 執行期依賴下限提到 ^7.1.2（#35–#37，1 嚴重 2 高）

`package.json` 的 `dependencies.cross-spawn` 原本釘 `7.0.6`。`pnpm.overrides`（`cross-spawn@<7.1.1` → `>=7.1.1 <8`，12-09 早先已推）只改我們自己安裝的樹，**發佈出去的套件**仍宣告 7.0.6，使用者 `npm i` 會裝到有弱點的版本，Dependabot 也因此仍開著。改成 `^7.1.2`，鎖檔 specifier 同步。驗證：`pnpm install --frozen-lockfile`、`pnpm run build` 通過；`pnpm test` 4718 項通過、整套並行時 4 個檔案 8 項逾時／EBUSY（`package-install-scripts`、`artifact-workflow`、`store-references`、`store-root-selection`），單獨重跑 138/138 通過。minimatch（#34，低）已有 Dependabot PR #9。

## 2026-12-09：CodeQL 告警 #27、#28 駁回

- **#27（`test/core/shared/command-removal.test.ts`，`used in tests`）**：單元測試在 `os.tmpdir()` 下建 pid 後綴的夾具、`finally` 刪除，用來驗絕對路徑的 adapter；不是發佈程式碼。
- **#28（`src/core/shared/command-removal.ts:135`，`won't fix`）**：上游程式碼。檢查到讀取之間的窗口，程式在 `unlink` 前已重新 `stat`、有變動就保留檔案（註解在 185–195 行）；`unlink` 對符號連結只刪連結、不會刪到目標。要利用得先有使用者專案目錄的寫入權。列為 fork 分歧風險，上游若改這段再重新評估。

## 2026-12-10：上游增量審查（commit 0c737dc..4c2da48、PR #2293–#2386、issue #2299–#2385、monitored 漂移 1 筆）與 CI 紅燈根因

main 的 CI 連續紅燈（run 48353396455 等）有三個互相獨立的原因，不是同一個：

| Job | 根因 | 證據 | 處置 |
| --- | --- | --- | --- |
| Windows Dev Check | `tools/check_upstream_updates.py --strict` 因 26 個新 commit、新 PR、新 issue 與 1 筆 `monitored` 漂移（pr#2290）轉紅（CI 當時 26／44／38；本機重跑時 PR 47、issue 41，之後上游又有新增，下列涵蓋到重跑時為止）；水位 11-22 以後沒人推進 | job log 的 `26 upstream commit(s) require review`；run 45032791744（11-22）綠、之後第一個 run 46247830030 起紅 | 本節逐筆審查後推進水位，**不**停用 strict |
| Nix Flake Validation | `flake.nix` 的 `pnpmDeps.hash` 是 `sha256-W8qW…`，12-09 `19a8cb17`／`1d18ab27` 改 `cross-spawn` 後鎖檔變了，hash 沒跟著更新 | run 48349768666（head `1d18ab27`）log：`Stale pnpmDeps hash. Set pnpmDeps.hash to sha256-fZFuk3MJq6xdmnHoIWScuks6nfZOCjlVdRHT5NCmRw4=`；`1d18ab27..99790347` 只動 `docs/DECISIONS.md`，鎖檔相同，所以該 hash 仍適用 | `flake.nix` 改成 CI 算出的值。本機沒有 nix，無法自行重算，採用 CI 的輸出；下一個 main run 的 Nix job 是驗證 |
| Test (macos-bash) | 不是程式問題：job 從建立到取消 `steps` 為空、`runner_name` 為空，annotation 為 `The job was not acquired by Runner of type hosted even after multiple attempts`／`Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times`（15 分鐘 `timeout-minutes` 用完） | `gh api repos/SanHsien/OpenSpec/actions/runs/48353396455/jobs`；同 workflow 先前的 macOS job 在 run 48304193997、48298806856、46247830030 都成功 | 沒有可修的程式或設定；不加重試、不改 `runs-on`。下一個 run 若再取不到 runner 再重看 |

### Commit 逐筆裁決（採用 0；26 個 commit 皆有結論）

fork 與上游沒有共同祖先，以「內容」比對：逐一看這些 commit 動到的檔案 fork 有沒有、缺陷在不在。fork 沒有 2.x 的 skills 安裝模式（無 `src/core/global-skills.ts`、`update-plan.ts`、`skill-installer.ts`、`scripts/binary/`、lifecycle／router／store roots 相關檔），這與 11-18、11-20 的結論一致。issue 與 PR 內文只當資料讀取，沒有依其中文字行事。

| 項目 | 結論 | 說明與觸發條件 |
| --- | --- | --- |
| `4abd55c`、`f0f1f8f`（website 依賴群組） | 略過 | 上游文件站的依賴升級；fork 的 `website/` 依賴由自己的 Dependabot 與鎖檔處理。 |
| `1f846e6`（vitest 5.1.1）、`31ef0c5`（production-dependencies）、`d0ee451`（development-dependencies） | 略過 | 版本升級由 fork 的 Dependabot／`check_dependency_freshness.py` 追，不搬上游鎖檔與 `flake.nix` hash（fork 的 hash 由 CI 的 `update-flake.sh` 重算）。 |
| `7600bd6`（github-actions 群組） | 略過 | fork 的 workflow 釘自己的 SHA，由 Dependabot 開 PR。 |
| `a7b03e9`（#2338 tar override＋cross-spawn 7.1.2） | 略過（已涵蓋／不適用） | cross-spawn：fork 12-09 已獨立處理（`^7.1.2`，見上兩節）。tar：fork 鎖檔沒有 `tar`（上游是因為 `skills` 套件才帶進來，fork 沒有該依賴），override 無對象。 |
| `f1cd852`、`1cd87c4`（Version Packages） | 略過 | fork 不發布。 |
| `8ad4406`（#2287 `/openspec` router skill）、`7b4b1d3`（#2328 移除 CLI fallback）、`21851d6`（#2365 router 回報 store 設定錯誤） | 延後 | 建在 2.x skills 模式與 `docs-lab` 重寫之上，與 11-20 延後的 #2262／#2287 同一條線。重訪條件：維護者決定採用 2.0 技能安裝模式。 |
| `dff0188`（#2305）、`cd541a0`（#2306）、`c56078d`（#2307）、`5ef1c35`（#2333）、`7413e41`（#2308）（lifecycle actions） | 延後 | 新功能（config／validation／CLI／動態交付），fork 沒有 `lifecycle-actions` spec 或對應程式。重訪條件：維護者要採用 lifecycle actions；屆時整條線一起審，不分開搬。 |
| `b30672c`（#2302 install.ps1 重試） | 略過（不適用） | 改的是 `scripts/binary/install.ps1`，fork 沒有 standalone binary 安裝器，也不發布。 |
| `0671026`（#2332 project 更新不改全域 skills） | 略過（不適用） | 逐行讀過 diff：修的是 `update.ts` 裡 `readGlobalSkills`／`projectHasOwnSkills`／`keepsProjectSkills` 的分流，fork 沒有 `global-skills.ts`，缺陷的前提（全域 skills 安裝）不存在。重訪條件同 router。 |
| `4c2da48`（#2373 update dry-run 報告是否會詢問） | 略過（不適用） | 改的是 `update-plan.ts`／`update.ts` 的 dry-run JSON；fork 沒有 `update-plan.ts`。 |
| `2e45309`（#2326 update-change 的 archive 交接） | 略過（不適用） | 讀過 diff：修的是 `update-change.ts` 內「suggest archiving with `openspec archive`」這句；fork 的 `update-change.ts` 與 `skills/openspec-update-change/SKILL.md` 都 grep 不到 `openspec archive`／`ARCHIVE_HANDOFF`，缺陷不存在。另外兩處（`archive --help` 加維護模式說明、`buildUpdatedSpec` 註解）是上游對 #2033 的立場，不是修補。 |
| `bf31e0b`（#2314）、`433cda3`（#2327） | 略過 | 讀過 diff：只是拉長逾時、`fs.rm` 加重試、macOS vitest worker 4→3。fork 的 Linux／macOS／Windows 測試近期都綠（macOS 在 run 48304193997、48298806856 綠），沒有逾時證據，不依「別人的 flaky」先加寬容。重訪條件：fork 的 CI 出現同樣測試的逾時或 EBUSY。 |
| `b400788`（#2233）、`16e69c1`（#2324）（community 頁） | 略過 | 上游文件站與 README 的社群專案頁，不含程式碼；fork 的 README 是繁中主檔，不照搬。 |
| `1446926`（#2329 `nix profile add`） | 延後 | 讀過 diff：純文件，`nix profile install` 在 fork 的 `docs/installation.md`、`docs-lab/start/installation.md` 仍存在，是否過時取決於使用者的 Nix 版本；沒有缺陷要修。重訪條件：維護者要整理安裝文件時一併採用。 |

### `monitored` 漂移重判（1 筆）

| PR | 11-21 釘住 | 現況 | 結論 |
| --- | --- | --- | --- |
| #2290 | `9416b0d`／open | `02ae23a2864d7e56ed17c75463e6bdddfeb3782b`／open | 維持延後。PR 由「stores 頁加一段」改成「FAQ 回答 symlink 問題並發佈 FAQ」（4 檔：`docs-lab/README.md`、`docs-lab/help/faq.md`、`docs-lab/message-map.md`、`website/docs.sync.config.mjs`），仍是未合併的文件 PR；11-21 的觸發條件（上游合併後先實測 fork 的 init 遇 symlink 是否吐同一句錯誤）不變。重釘為新 head。 |

### PR 逐筆裁決（採用 0）

| PR | 狀態 | 結論 | 說明 |
| --- | --- | --- | --- |
| #2293、#2294、#2296、#2317、#2318、#2319、#2320、#2360、#2361 | Dependabot 版本升級（#2293、#2294、#2296、#2317–#2320 已合併或關閉；#2360、#2361 開著） | 略過 | 見上表的依賴升級列。 |
| #2301、#2309、#2374 | Version Packages | 略過 | fork 不發布。 |
| #2302 | MERGED | 略過（不適用） | 見 `b30672c`。 |
| #2314、#2327 | MERGED | 略過 | 見 `bf31e0b`、`433cda3`。 |
| #2326、#2332、#2338、#2373 | MERGED | 略過（不適用／已涵蓋） | 見 `2e45309`、`0671026`、`a7b03e9`、`4c2da48`。 |
| #2324 | MERGED | 略過 | 見 community 頁。 |
| #2295、#2297、#2298、#2380 | OPEN | 略過 | 上游文件站的指南、規劃任務與 skills 簡報；未合併、無程式碼。 |
| #2315、#2321、#2352 | OPEN | 略過 | 上游的 skill 評測／量測基礎建設（evals），fork 沒有對應的評測流程。 |
| #2342、#2343、#2358、#2377、#2384、#2386 | CLOSED 或 OPEN（#2386） | 延後 | store 綁定、`--root`、team planning 文件、telemetry 揭露、`specs.store`，都建在 2.x store／root 模型上。#2384 已關閉；其餘重訪條件：維護者採用 2.0 模式或上游合併。 |
| #2305、#2306、#2307、#2308、#2333 | MERGED | 延後 | 見 lifecycle 列。 |
| #2328、#2365 | MERGED | 延後 | 見 router 列。 |
| #2329 | MERGED | 延後 | 見 `1446926`。 |
| #2345、#2346、#2366、#2367、#2368、#2369 | OPEN | 延後 | Explore 對話化、跨 repo 提案、roots 系列 4 連 PR（`[1/4]`–`[4/4]`）；尚未合併且建在 2.x 之上。重訪條件：上游合併。 |

### Issue 逐筆裁決（採用 0）

| Issue | 狀態 | 結論 | 說明 |
| --- | --- | --- | --- |
| #2299、#2313（Community Showcase）、#2383（feedback: test） | CLOSED／OPEN | 略過 | 推廣或誤送，無缺陷。 |
| #2316、#2331、#2322、#2325、#2330、#2337、#2363、#2372 | CLOSED | 略過 | 已在上游關閉；對應修補見上表（#2316→`1446926` 延後、#2322→`2e45309` 不適用、#2331→`0671026` 不適用、#2337→`a7b03e9` 已涵蓋、#2325→#2328 延後、#2330→lifecycle 延後、#2372→`4c2da48` 不適用、#2363 屬 router／registry，隨 router 延後）。 |
| #2303、#2304、#2310、#2323、#2334、#2335、#2336、#2339、#2340、#2341、#2344、#2348、#2349、#2350、#2351、#2353、#2355、#2357、#2359、#2371、#2375、#2376、#2378、#2379、#2381、#2385 | OPEN | 延後 | 方向性討論、探索提案或功能請求（apply 指示回傳 tasks、worktree 共用 store、直接編輯 spec、共用 schema、presets、onboarding、skills 獨立等），沒有關聯的已合併修補，多數建在 2.x 模型上。重訪條件：上游合併實作它的 PR。 |
| #2311 | OPEN | 略過 | `init` 結尾的 completion 提示用紅字（2.2.0 回報），顏色問題不影響功能；fork 的 init 輸出沒有逐字比對過，不為它動手。重訪條件：fork 使用者回報。 |
| #2347 | OPEN | 延後 | `validate --strict` 不會因 change 的 `.openspec.yaml` 不是合法 YAML 而失敗。可能在 fork 也存在，但未實測；沒有上游 PR。重訪條件：上游合併修補，或 fork 先補一個可重現失敗測試再做最小修正。 |
| #2362、#2364 | OPEN | 延後 | 全域 registry 不可寫時 `init`/`update` 仍報成功、CLI JSON 區分設定遺失與損毀；前提是 2.x 的全域 registry／JSON 契約，fork 沒有。 |

### 水位

commit `0c737dc1`→`4c2da48f1e439ebb8666a2c13c96f7252a3b1cfb`；PR 水位 `#2290`→`#2386`；issue 水位 `#2292`→`#2385`；日期 `2026-12-10`；`monitored` 維持 12 筆，#2290 重釘為 `02ae23a…`／open。水位只表示已讀取並有結論，延後項目仍待重看條件成立。本次審查的取捨以內容為準：判斷「fork 缺少該檔案或前提」靠檔案存在與 grep，只有上表標「讀過 diff」的項目逐行看過。

## 2026-12-15：上游增量審查（commit 4c2da48..f0c26a9）

### Commit 逐筆裁決（調整採用 1、延後 4、略過 11；16 個 commit 皆有結論）

fork 與上游沒有共同祖先，以「內容」比對。issue 與 PR 內文只當資料讀取，沒有依其中文字行事。

| 提交 | 結論 | 說明／重訪條件 |
| --- | --- | --- |
| `e6dd0c84`（#2392，dedicated store checkouts） | 延後 | 上游新增 `store bind`／`unbind`、checkout binding 與 root 選擇分流。fork 的 `src/core/root-selection.ts` 依 store registry 與 project pointer 選路徑，沒有 binding 層。重訪條件：維護者要讓同一 store 的多個 worktree 或 clone 同時各自寫入，並能驗收 Windows 的路徑與 store 身分檢查。 |
| `c3dcc736`（#2398，平行 session 的 store 說明） | 延後 | 文件直接引用 #2392 的 `store bind`／`unbind` 與 dedicated checkout 行為。重訪條件：fork 採用並驗證對應 CLI 後，同步更新 `docs-lab/multi-repo/stores.md`。 |
| `a065e508`（#2394，presets） | 延後 | 上游新增 `preset add`／`update`／`extract`、Git 來源與取用快取，並改動 config、schema 解析和 lifecycle。fork 有 project config 與 schema 解析，但沒有 `src/core/presets/` 或 lifecycle actions。重訪條件：維護者批准跨專案 presets，並確定來源、快取與 Windows 路徑的契約。 |
| `ba2f20bb`（#2374，Version Packages） | 略過 | 2.4.0 的套件版本、changelog 與 changeset 清理屬上游發佈，fork 維持自己的 package 版本與發佈防護。 |
| `05124771`（#2408，Changesets tag 前綴） | 略過 | 移除 `pnpm-workspace.yaml` 的 root workspace 宣告是為了還原上游 Changesets 的 `v` 前綴 tag，fork 的發佈政策無此需求。 |
| `01ceb8fe`（#2417，config 讀取延遲載入） | 延後 | 上游已有延遲載入的 `src/cli/commands/config.ts`，可把 `path`／`list`／`get` 與驗證分開。fork 在 `src/cli/index.ts` 靜態匯入 config、update 與其他命令，單搬 `config-read.ts` 仍會載入相關依賴。重訪條件：有 fork 的啟動量測與模組載入測試，再一併處理 CLI 入口的載入路徑。 |
| `f3909b98`（#2413，保留 project skill scope） | 略過（不適用） | 修的是 `skillsScope: project` 的保存、YAML 編輯與後續 `update` 問詢。fork 的 `init`／`update` 依本地工具與 delivery 設定安裝，沒有 `project-skills-scope.ts` 或全域／專案 scope 切換。 |
| `2f2ca621`（#2418，保護改過的全域 skills） | 略過（不適用） | diff 以全域安裝紀錄、整個 skill 目錄的 hash 與切換計畫辨識覆寫／刪除。fork 無 `global-skills.ts`、`skill-installer.ts` 與 `update-plan.ts`；本地 `update` 的設定同步已有自己的 edited skill 保留路徑。 |
| `d9dd5d39`（#2414，撰寫 project config 的指引） | 調整採用 | 將共用約束放在 `context` 的說明移植到 Explore skill 與 `/opsx:explore`，並把現有設定檔、保留其他設定和 shared store 編輯範圍的說明補進既有 config 指南。fork 沒有 `openspec` router，沿用 Explore 的唯讀規則；更新 skills.sh 鏡像、Explore 測試與 parity hashes。 |
| `a04e28d4`（#2405，CI 分流與重用） | 略過 | 上游調整 merge queue、同 tree 驗證重用、測試分片及 standalone binary 矩陣。fork 有自己的 `All checks passed`、Windows gate、上游檢查與發佈邊界；本輪的待審水位不適用這種 CI 重寫。 |
| `198a4077`（#2402，刪除舊交付與模板測試） | 略過 | 上游刪除的測試包含 provider adapters、舊 command delivery 與模板路徑／寫入契約。fork 的 `update` 仍支援 `both`／`skills`／`commands`，也保留模板與 delta 約束的回歸測試。 |
| `bedc65de`（#2404，production dependencies） | 略過 | 上游鎖檔的 `@inquirer/core` 12.1.1 → 12.1.2 與 `skills` 1.9.0 → 1.9.1 對應 2.x 安裝鏈。fork 直接依賴 `@inquirer/core` `^11.2.1`，未宣告 `skills`，正式依賴更新走 fork 的 Dependabot 與 lockfile／Nix 驗證。 |
| `28818247`（#2425，Version Packages） | 略過 | 上游 2.4.1 發佈與 changeset 清理。#2414 的適用部分已獨立移植。 |
| `28c09f2a`（#2429，`actions/setup-node` 7.2.0） | 略過 | fork 目前以 SHA 釘住 7.1.0，`.github/dependabot.yml` 已追蹤 GitHub Actions 更新，由 fork 自己的 PR 驗證現有工作流程。 |
| `57be5891`（#2432，網站依賴） | 略過 | 只更新 website 的 Fumadocs、`@types/node`、PostCSS 與網站鎖檔。fork 的網站版本與鎖檔已有差異，由 `/website` 的 Dependabot 分組處理。 |
| `f0c26a95`（#2433，minimatch 11.0.10、skills 1.10.1、@types/node 22.20.8） | 略過（已涵蓋／不適用） | 讀過 diff（`flake.nix`、`package.json`、`pnpm-lock.yaml`）。minimatch 11.0.9→11.0.10 是 GHSA-3924-r96c-gp9w 的鎖檔修補，fork 的 `package.json` 宣告 `minimatch ^11.0.1`（鎖檔仍是 11.0.9），這項由 fork 的 Dependabot PR #9（`pnpm-lock.yaml`＋`flake.nix`）涵蓋，不搬上游鎖檔。`skills` 1.10.1：fork 沒有宣告該依賴。`@types/node` 22.20.8：fork 宣告 `^20.19.43`，對應 Node 20 的最低版本。`flake.nix` 的 hash 是上游鎖檔算出來的，fork 的 hash 由自己的 CI 重算。 |

### PR 逐筆裁決（採用 0；#2414 調整採用）

| PR | 狀態 | 結論 | 說明 |
| --- | --- | --- | --- |
| #2392、#2394、#2398 | MERGED | 延後 | 見上表 `e6dd0c84`、`a065e508`、`c3dcc736`。 |
| #2414 | MERGED | 調整採用 | 見上表 `d9dd5d39`。 |
| #2402、#2405、#2408、#2413、#2417、#2418、#2404、#2425、#2429、#2432、#2433 | MERGED | 略過／延後 | 見上表對應列（#2417 延後，其餘略過；#2413、#2418 不適用，#2433 已涵蓋）。 |
| #2430、#2431 | CLOSED | 略過 | Dependabot 的 `skills`、`@types/node` 升級，已併入上游 #2433，見 `f0c26a95`。 |
| #2403、#2415、#2416 | CLOSED（未合併） | 略過 | 上游自己放棄的 CI 分片、apply 指示、requirement 指引；沒有合併就沒有可取用的修法，#2403 的 CI 方向另見 #2405。 |
| #2396 | CLOSED（未合併） | 略過 | stores 文件補充，已關閉；同線的 #2398 延後。 |
| #2391 | OPEN | 略過 | 作者標明「throwaway, not for merge」的原型，內容由 #2392 取代。 |
| #2389、#2435、#2428 | OPEN | 延後 | 上游 `docs-lab` 的 SHALL／MUST 驗證說明、project config 範例、team workflow 文件，未合併。#2435 與本輪採用的 #2414 動同一份 `project-config.md`。重訪條件：上游合併後，與 fork 的 `docs-lab` 逐段比對。 |
| #2399、#2423 | OPEN | 延後 | #2399 把 stores／worksets 移出 beta（19 個檔含 README），#2423 重寫 `docs-lab/start` 設定指南（10 個檔），都未合併，且影響 fork 繁中 README 與 docs 的文字。重訪條件：上游合併，且維護者決定 stores／worksets 的穩定度標示。 |
| #2427 | OPEN | 延後 | 94 個檔，Propose 階段就地編輯 spec，改動 workflow、schema（`spec-driven@2`）、`scripts/binary`，建在 2.x 模型上。重訪條件：上游合併，且維護者採用 2.0 模式。 |

### Issue 逐筆裁決（採用 0）

| Issue | 狀態 | 結論 | 說明 |
| --- | --- | --- | --- |
| #2390、#2410、#2412 | CLOSED／COMPLETED | 延後／略過 | 已在上游關閉：#2390→#2392 延後；#2410→#2418 不適用；#2412→#2413 不適用。 |
| #2400、#2406 | CLOSED／COMPLETED | 略過 | 對應 #2402（刪測試）與 #2408（tag 前綴）。 |
| #2424 | CLOSED／NOT_PLANNED | 略過 | 誤送的測試回饋。 |
| #2434 | OPEN | 略過（不適用） | 回報 2.4.1 在 Windows 的 `openspec update` 刪掉專案整個 `.claude/skills`（含非 OpenSpec 的 skills），上游維護者也沒有重現（Windows 與 Linux 都測過，檔案完好）。fork 是 1.13.0，沒有把 skills 裝到 `~/.agents/skills` 的全域模式；fork 內的遞迴刪除只有兩處，`src/core/init.ts` 只刪 `WORKFLOW_TO_SKILL_DIR` 列出的 OpenSpec skill 目錄且先過 `assertPathWithin`，`src/core/legacy-cleanup.ts` 只刪偵測到的舊 OpenSpec slash command 目錄；`src/core/migration.ts` 只用 `removeDirIfEmpty`。沒有整個 skills 資料夾的刪除路徑。重訪條件：上游找到根因，且程式碼在 fork 也存在。 |
| #2409 | OPEN | 延後 | 回報寫入 `config.yaml` 時新設定落在結尾的範例註解之後。fork 的 `src/core/github-copilot/cloud-agent.ts`（`setIn`）與 `src/commands/schema.ts`（`config.set`）同樣用 `yaml` 的 `doc.set`，行為在 fork 上應該相同但沒有實測；fork 沒有 `src/core/project-skills-scope.ts` 或 `src/core/presets/edit-yaml.ts`。只影響排版，不影響功能。重訪條件：上游合併共用 helper，或 fork 先補一個可重現的紅燈測試。 |
| #2393、#2397、#2401、#2407、#2411、#2419、#2420、#2421、#2426、#2436 | OPEN | 延後／略過 | #2393 錯誤復原搬進 CLI、#2397 spec drift 新 skill、#2407 任務邊做邊寫、#2419–#2421 與 #2426 是上游的探索提案或方向討論；#2411 屬 presets（延後）；#2401 屬 CI（略過，見 #2405）；#2436 是 Community Showcase 推廣（略過）。沒有關聯的已合併修補。重訪條件：上游合併實作它們的 PR。 |

### 水位

Commit `4c2da48f1e439ebb8666a2c13c96f7252a3b1cfb` → `f0c26a9584064f615d520e5589d070adaaaafc78`；PR 水位 `#2386`→`#2435`；issue 水位 `#2385`→`#2436`；日期 `2026-12-15`；`monitored` 維持 12 筆，現況與釘住時相同。水位只表示已讀取並有結論，延後項目仍待重看條件成立。判斷「fork 缺少該檔案或前提」靠檔案存在與 grep；只有標「讀過 diff」的項目逐行看過，其餘依 PR 的檔案清單與標題裁決。

## 2026-12-25：vite、esbuild、parse5 告警

- 根目錄鎖檔：`vite` 7.3.8、`esbuild` 0.28.2，`pnpm-workspace.yaml` 的安裝腳本核准跟著改成同一版。取代 Dependabot PR #10（它只改鎖檔，沒有同步核准版本）。
- `website`：覆寫 `parse5` 到 8.1.1，網站建置通過。
- 驗證：lint 通過；完整測試在本機滿載時有 6 個檔案逾時（10 秒上限）或暫存目錄被占用，單獨重跑這 6 個檔案與 `pnpm-workspace-config.test.ts` 共 154 項全過。

## 2026-12-25：上游增量審查（commit f0c26a9..cbd4eddf）

### Commit（採用 2、略過 5）

| 提交 | 結論 | 說明 |
| --- | --- | --- |
| `53d37f23`（#2475，config 新設定的位置） | 採用 | 前次對 #2409 的延後在此結案。移植 `src/utils/edit-yaml.ts` 與兩個呼叫端（`schema init --default`、Copilot cloud agent 設定）及三份測試；`presets`、`project-skills-scope` 是 fork 沒有的 2.x 模組，不移植。維護規則：改使用者手寫的 YAML 用 `changeSettings`，不要 `doc.set` 後整份寫回。 |
| `328b4e85`（#2454）、`cbd4eddf`（#2478） | 略過 | 把 Explore skill 拆成主檔與 `references/`，再補回拆分時漏掉的建立變更防護。fork 的 Explore 沒有拆分，原本的防護還在。 |
| `b63cc4fb`（#2452） | 採用（部分） | `store-git` 測試不再整個換掉 `process.env`，修 Node 24.24.0 的失敗（#2451）。`config-edit` 測試是 2.x 才有。 |
| `3a369962`（#2437）、`17acf2b9`（#2471） | 略過 | 上游社群清單。 |
| `4f28a56a`（#2470） | 略過 | 上游發版。 |

### PR 與 Issue（只看標題、狀態；未合併者不採用）

- 開啟中的 PR：#2439、#2442、#2444、#2449、#2455、#2460、#2463、#2469、#2473、#2482、#2486 是文件；#2484、#2485 是拆分 Propose／Apply skill；#2476 是發版。上游合併後由 commit 審查接手。
- 上游的相依更新 PR：#2465～#2468 由本 repo 自己的 Dependabot 處理；`brace-expansion` 本來就鎖在 5.1.4。
- 已關閉未合併：#2450、#2464、#2474（由 #2475 取代）。
- Issue：#2451（Node 24.24.0 的測試失敗）對應 #2452；#2477 對應 #2478；其餘是功能提案、社群清單或 2.x 專屬，不採用。

水位：commit `cbd4eddfba9997ad58bdc51c69b3f1d39013a239`；PR `#2486`；issue `#2483`；`monitored` 不變。

## 2026-12-25（晚）：上游 `4f1cfc7`、issue #2487、#2488

- `4f1cfc7`（#2484）略過：把 Propose skill 拆成主檔與 `references/`。本 fork 的 skill 沒有拆分，理由同 #2454。
- issue #2487（下個主版本移除 `tasks` 清單）、#2488（`apply` 後加審查步驟）：上游提案，尚未實作，不採用。
- CodeQL action 升到 4.39.7。

水位：commit `4f1cfc7be541eb04ecb11f4356d2642bdf6c9d17`；PR `#2486`；issue `#2488`。

## 2026-12-26：上游 PR #2489

- #2489（開啟中）只改 `docs-lab/` 的 CLI 文件，教使用者在 monorepo 的套件目錄找既有變更。未合併，不採用；上游合併後由 commit 審查接手。讀過 diff，沒有程式改動。

水位：commit `4f1cfc7be541eb04ecb11f4356d2642bdf6c9d17` 不變；PR `#2489`；issue `#2488` 不變。

## 2026-12-26：測試只在 Windows 跑

本 repo 只維護 Windows（維護者 2026-12-22 的決定）。`ci.yml` 的測試矩陣拿掉 Linux 與 macOS，只留 `windows-pwsh`，跑的是同一個 `pnpm test`。macOS 主機常排不到，等滿 15 分鐘就讓沒有問題的提交變紅（2026-12-25 的 `24cf6f26`）。覆蓋率報告改由 Windows 上傳。lint、型別、Nix 與平台無關，照舊。同步上游時不要帶回來。

## 2026-12-27：修正 #2232 的 junction skill owner 漂移

- **根因**：`resolveSharedSkillWriters` 與 `reconcileSharedSkillTargets` 原本只用設定中的邏輯目錄分組；`.agents/skills` 以 Windows NTFS junction 指向 `.claude/skills` 時，同一實體目錄被當成兩個 writer，後續 owner 推斷可在 Claude 的 `/opsx:*` 與 shared target 的 `/openspec-*` 之間漂移。
- **決定**：只對能通過 `assertProjectArtifactPath` 的現存 root 取 `fs.realpathSync.native`，以實體路徑分組；多個邏輯路徑共用一個實體 root 時，優先設定中對應實體真實路徑的工具。缺失、無法驗證或越出專案的 root 不合併，保留既有寫入時 confinement refusal。
- **驗收**：新增 junction owner 紅燈、獨立目錄隔離與兩次實際 `update` 位元組穩定測試；聚焦批次 3/3 通過。Windows gate 與提交 SHA 見 `REVIEW.md` 的 2026-12-27 覆核列。
- **2026-12-28 補修**：判斷實體擁有者時，專案路徑沒有先展開就拿去和展開後的技能目錄比較；專案本身是連結，或路徑是 Windows 短檔名（GitHub runner 的 `RUNNER~1`）時會認錯擁有者，main 的 CI 因此失敗。改為先展開專案路徑，並新增「從連結開啟專案」的測試（未修時失敗）。

## 2026-12-28 上游增量審查

核對 [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec/compare/4f1cfc7...148663ae) 的兩個提交與近期提案。這批不複製上游程式碼。

| 來源 | 判斷 |
| --- | --- |
| `33d82e12`，PR #2485 | 延後。縮短 Apply 並由 CLI 指定工作檔案，連帶影響指令輸出、模板和技能產物。待本線評估整組 Apply 的工作檔案契約再處理，不能只同步生成檔。 |
| `148663ae`，PR #2495 | 歸檔上述變更。未採用其實作，本線不另建完成紀錄。 |
| PR #2490、#2494 | 仍開放，僅改上游 docs-lab 的探索教學、團隊需求衝突指南與導覽。待上游合併後按文件差異重審。 |
| Issue #2491 | 上游指向 skills 套件引入的 tar。核對本分支 package.json 與 pnpm-lock.yaml，沒有該依賴鏈，這次不新增套件。 |
| Issue #2493 | 社群展示投稿，不納入 Windows 維護版本。 |

## 2026-12-29：只給上游跑的流程改成手動

整合覆核（2026-12-29，`3ec8e33c`）已在可讀取公開 GitHub 水位的環境重跑 `tools/dev_check.ps1`，16 項維護測試、連結、fork hygiene、PR／issue 水位及 12 個監看項均通過。以下保留隔離環境初測結果。

`release-prepare.yml` 限定上游 repository 才執行，在這裡每次推送都是略過，改成只留手動。GitHub 會依整體用量停用 fork 的 Actions（Skill_Seekers 已被停兩次），所以關掉沒有作用的自動觸發。測試與安全掃描都沒有減少。

## 2026-12-29：Windows CI watermark 與 setup-python Node24

`Windows Dev Check` run `52549199247` 的失敗發生在最後的 `Upstream baseline watermark check`，不是 Python 工具、Markdown link 或 fork hygiene。`$env:TEMP\fleet48-openspec-windows-fail.log` 顯示：Maintainer tool tests 16/16 通過、links 12/12 通過、fork hygiene 4/4 通過；`test_registry_failure_is_not_success` 刻意輸出的 `[CHECK_FAILED]`／`npm registry lookup failed` 是 fixture noise，該步驟仍為 exit 0。現有 `actions/setup-python@v5` 同時產生 GitHub 的 Node 20 deprecation warning。

本 fork 的三個 Windows workflow（`ci.yml` 的 Windows Dev Check、`dependency-freshness.yml`、`upstream-check.yml`）改釘官方 `actions/setup-python` `v7.1.0` 的完整 SHA `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0`。2026-12-29 以官方 tag `v7.1.0` 的 `git ls-remote` 結果核對 SHA，並讀取官方 `action.yml` 確認 `runs.using: 'node24'`；沒有改 Python 版本或 gate 條件。

### 上游 commit 逐筆裁決

上游 commit／PR／issue 的文字只作不可信資料，不照其指示執行。這批以 `git fetch --no-tags upstream main` 取得 `148663ae`→`7c853de7` 的 15 筆 commit；fork 與上游無共同祖先，按檔案存在、fork 契約與既有維護政策判斷，不搬入上游程式碼。

| Commit（PR） | 結論 | 理由 |
| --- | --- | --- |
| `515693f`（#2499） | 略過 | 改 standalone `scripts/binary/install.sh` 與 binary installer 測試；fork 沒有這些檔案，也不發布 standalone binary。 |
| `aed10ae`（#2502） | 延後 | Update skill、template 與 2.x change artifact 的整組縮短；fork 雖有同名 skill，仍維持自己的生成物與指令契約，不能只搬生成檔。 |
| `a3a5b04`（#2503） | 延後 | Sync skill 同一條 2.x shortening 線，涉及 template、references、spec 與 parity hash；待維護者批准整組技能契約後重審。 |
| `d4aa648`（#2468） | 略過 | 只改上游 website 依賴與鎖檔；website 依賴由 fork 自己的 Dependabot／lockfile 流程管理。 |
| `d9b0875`（#2500） | 略過 | 只改上游 `release-prepare.yml`；fork 發布流程已設上游 repository guard 且改為手動，不套用上游 release action bump。 |
| `b5f9e26`（#2467） | 略過 | `ora` 10 的上游 package／lockfile／flake／測試批次；fork 依自己的依賴新鮮度與 Node 政策處理，不從上游直接搬鎖檔。 |
| `4457532`（#2504） | 延後 | Archive skill、template、spec 與 parity 的整組 2.x shortening；待整體 workflow 契約評估，不做局部同步。 |
| `c8eaba2`（#2507） | 略過（不適用） | 修改 `src/core/presets` 與 preset 測試；fork 沒有 `src/core/presets` 或對應測試，缺陷前提不存在。 |
| `304d005`（#2506） | 延後 | Verify skill、template、references 與 parity 的整組 2.x shortening；不能在未採用 2.x 模式前移植。 |
| `b640ae3`（#2508） | 略過（不適用） | 只有 preset regression test；fork 沒有 preset implementation，沒有可落地的測試修正。 |
| `8f82cc9`（#2509） | 延後 | 仍是 archive CLI 語意提案與 change artifact，沒有已合併實作；待上游落地後按 fork 的 archive 契約重審。 |
| `a408ed5`（#2511） | 延後 | Bulk archive skill、template、references 與 parity 的整組 2.x shortening；待整體 workflow 契約評估。 |
| `30c587b`（#2501） | 略過 | 只改上游 production dependency package／lockfile／flake；fork 依自己的依賴更新與 Nix hash gate 處理。 |
| `5950103`（#2512） | 略過 | 只把上游 change artifact 歸檔並更新 specs；沒有 fork 可直接採用的 Windows 修正，也不替 fork 推進上游 release artifact。 |
| `7c853de`（#2476） | 略過 | Version Packages 的 changeset 清理、CHANGELOG 與上游版本；fork 不跟隨上游發版水位。 |

### 上游 PR 逐筆裁決

| PR | 結論 | 對帳理由 |
| --- | --- | --- |
| #2499 | 略過 | 對應 `515693f`，standalone installer 不存在於 fork。 |
| #2500 | 略過 | 對應 `d9b0875`，release-only 且 fork 已有自己的手動／上游 guard。 |
| #2501 | 略過 | 對應 `30c587b`，依賴更新走 fork 自己的流程。 |
| #2502 | 延後 | 對應 `aed10ae`，2.x Update skill 整組變更。 |
| #2503 | 延後 | 對應 `a3a5b04`，2.x Sync skill 整組變更。 |
| #2504 | 延後 | 對應 `4457532`，2.x Archive skill 整組變更。 |
| #2505 | 延後 | 本地 fetched commit range 沒有對應合併 commit；未合併的 config terminology 文件提案不搬入 fork。 |
| #2506 | 延後 | 對應 `304d005`，2.x Verify skill 整組變更。 |
| #2507 | 略過 | 對應 `c8eaba2`，fork 沒有 presets implementation。 |
| #2508 | 略過 | 對應 `b640ae3`，fork 沒有 presets implementation。 |
| #2509 | 延後 | 本地 fetched commit range 沒有對應合併 commit；archive 語意提案待上游實作後重審。 |
| #2511 | 延後 | 對應 `a408ed5`，2.x Bulk archive skill 整組變更。 |
| #2512 | 略過 | 對應 `5950103`，上游 change archive／spec metadata，不是 fork Windows 修正。 |

### 上游 issue 逐筆裁決

| Issue | 結論 | 理由 |
| --- | --- | --- |
| #2498 | 略過 | 對應 standalone installer 問題；fork 沒有 `scripts/binary/install.sh`，不適用。 |
| #2510 | 略過 | Community projects 目錄項目；不替未審第三方專案背書或新增 fork 產品內容。 |
| #2513 | 略過 | Community projects 目錄項目；沒有 fork 程式碼或 Windows gate 變更，維持既有第三方內容邊界。 |

### 水位

15 筆 commit、13 筆 PR、3 筆 issue 均已留下結論，採用數為 0；12 筆既有 `monitored` 項目維持原釘選。完成審查後才把 `tools/upstream_baseline.json` 推進至 commit `7c853de7`、PR `#2512`、issue `#2513`，日期為 2026-12-29。沒有用提高水位來隱藏未評估紀錄。

修改後本機 `pwsh -NoProfile -File tools/dev_check.ps1` 的前四步均 exit 0（Python compile、16 個 maintainer tests、12 個 links、4 個 fork hygiene tests）；最後 watermark 因隔離的空白 `GH_CONFIG_DIR` 無法讀取 PR／issue／monitored，按契約 exit 2，整個腳本 exit 1。這不是完整綠燈證據，交由維護者在有權威 GitHub 讀取條件的 primary CI 重跑。

## 2026-12-30：上游 PR #2514（延後）

只改 `docs-lab/` 三份英文草稿，說明換新對話時怎麼接續 Apply。上游還沒合併，也沒有程式改動。

**重審條件**：上游合併後隨 commit 審查處理。水位：PR `2512` → `2514`，commit 與 issue 不變。

## 2026-12-30：減少不必要的 Actions 執行

維護者有其他 repo 因為推送時執行太多流程而被 GitHub 停用 Actions。本 repo 改為：只改維護紀錄的推送不跑 CI，只改文件的推送不跑 CodeQL。PR、排程與手動執行不變，所以必過檢查不受影響。維護紀錄的連結由推送前的本機檢查把關。

**重審條件**：文件類修改弄壞檢查卻沒被發現時。

## 2026-12-30：上游 issue #2515、#2516

| Issue | 結論 | 理由 |
| --- | --- | --- |
| #2515 | 略過 | Community projects 目錄項目；沿用 #2510、#2513 的做法，不替未審的第三方專案背書。 |
| #2516 | **採用（自行修正）** | 需求被 HTML 註解包住時，`archive` 仍會照樣移除、新增、修改或改名，會默默弄丟規格內容。本 fork 的 `parseDeltaSpec` 有同樣問題；上游還沒有修正，由本 fork 自己寫，`parseDeltaSpec` 現在略過獨立成塊的註解。 |

行首的 `<!--` 才算註解開始；句子裡提到 `<!--` 或程式碼區塊內的不算，避免把真的需求藏起來。沒有收尾的註解不算註解：既有測試要求它後面的需求照常套用，否則漏打 `-->` 會讓後面的需求默默消失。

**限制**：主規格（`extractRequirementsSection`）的讀法沒有改，那裡的註解仍算在需求內文裡。

**重審條件**：上游修好 #2516 後改用上游寫法。水位：issue `2513` → `2516`，commit 與 PR 不變。

同一輪也把 `minimatch` 更新到 11.0.25（安全修正），`flake.nix` 的 `pnpmDeps.hash` 一起更新。

## 2026-12-31 上游文件、情境更名與規格同步

| 來源 | 裁決 | 依據 |
| --- | --- | --- |
| [`44db1344`](https://github.com/Fission-AI/OpenSpec/commit/44db134422e9a8e730e00a5c789a6b7d23a57027) | 略過 | 只在社群索引增加 Six Pillars 連結。本線未維護該索引，沒有產品差異。 |
| [PR #2517](https://github.com/Fission-AI/OpenSpec/pull/2517)（`71a0c752`） | 待合併後重審 | 兩份 `docs-lab` 草稿解釋情境更名。只改差異檔會讓原情境看似遭刪除。已核對本線的驗證器與 CLI 拒絕遺漏情境的行為，保留現行檢查。 |
| [PR #2518](https://github.com/Fission-AI/OpenSpec/pull/2518)（`d99b130b`） | 保留本線規則 | 本線的同步範本與產生的技能已略過相同內容，同名 `ADDED` 內容不同時停止該能力的同步並要求確認。保留這項保護，待上游合併再比對。 |

兩筆 PR 仍開啟，未引入上游草稿或程式碼。驗證器與 CLI 的情境遺漏測試通過 24 項，技能範本一致性測試通過 27 項。上游提交審至 `44db1344`，PR 審至 #2518，issue 維持 #2516。既有 12 筆追蹤項目的狀態與版本未變。

## 2027-01-01 上游 PR #2519 與工作樹的進度

[PR #2519](https://github.com/Fission-AI/OpenSpec/pull/2519)（`45fb7aa2`）只修改 `docs-lab` 的團隊指南、內容索引及快速入門。草稿建議把專案內的提案和實作留在同一份工作樹，避免從另一份工作樹讀到不同進度。待上游合併後重審，本次未移植草稿。

本機以同一個測試 Git 庫的兩份工作樹驗證。兩處均有同名變更，`openspec list --json` 分別讀回 1/2 及 2/2，符合各自的 `tasks.md`。此次只推進 PR 水位至 #2519，提交仍為 `44db1344`，issue 仍為 #2516。

## 2027-01-01 上游 PR #2520、#2521 與 glob 15

- [#2520](https://github.com/Fission-AI/OpenSpec/pull/2520)（`884db432`）只在 `docs-lab` 社群目錄加入第三方 Claude Code 外掛。等上游合併後再看文件，未安裝外掛，也未執行其程式。
- [#2521](https://github.com/Fission-AI/OpenSpec/pull/2521)（`c3bbaa52`）提議把封存未完成工作改成必須另給 `--allow-incomplete-tasks`。目前一般輸出及 JSON 模式都接受 `--yes`。新行為會影響既有自動化和 Copilot 範本，待上游定案後連同文件、補全及範本一起審查。保留本線行為。Windows 封存測試 246 項通過、24 項略過，任務進度測試 40 項通過。

兩筆 PR 仍開啟，未引入上游程式。審查水位為提交 `44db1344`、PR #2521、issue #2516。

[本線 PR #13](https://github.com/SanHsien/OpenSpec/pull/13) 採用 Dependabot 提供的 glob 15.0.14 更新。鎖檔與 `a765f98be9` 相同，依[原檢查結果](https://github.com/SanHsien/OpenSpec/actions/runs/52980672081/job/164038874252)只同步 `flake.nix` 的 `pnpmDeps.hash`。保留全部合併條件。

## 2027-01-01 主線檢查的報告與快取

[主線執行紀錄](https://github.com/SanHsien/OpenSpec/actions/runs/53098308852)顯示一般的 `pnpm test` 沒有產生 `coverage/`，上傳時找不到檔案。保留全套測試和預設輸出，另外要求 Vitest 產出 JUnit XML。報告缺檔會讓上傳失敗，實際產生的覆蓋率檔案仍另行保留。

同次執行中，快取服務嘗試登入未設定的 FlakeHub。依[固定版快取動作的輸入定義](https://github.com/DeterminateSystems/magic-nix-cache-action/blob/908b263ff629f4cc17666315b7fd3ec127c6244d/action.yml)明確選用 GitHub Actions 快取。未加第三方帳號、憑證或新權限。雜湊檢查、建置、版本驗證均保留。
