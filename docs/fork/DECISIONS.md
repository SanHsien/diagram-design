# 維護決策

## 2026-08-28：建立 Windows-first 維護型 fork

**決定**：fork `cathrynlavery/diagram-design`，保留 MIT 與完整歷史，預設分支維持 `main`。本線聚焦 Windows 開發 gate、fork overlay 文件，以及逐筆審查的上游追蹤。根目錄 `README.md` 保持上游英文。

**理由**：上游已經是可跑的編輯級圖表 skill（39 種類型、純 HTML + SVG、跨平台產品 CI）。缺的是 Windows 11 上可重現的 overlay 驗收骨架，以及「PR 只打本 fork」的硬邊界。直接用上游 repo 難以長期記錄 fork 取捨。`verify-docs-sync.py` 把英文 README 當契約，不能改寫成繁中主檔。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者與 MIT 標示。
- 不把產品 skill 或範例 HTML 翻譯成繁體；產品語言跟隨上游。
- 不把 Playwright 像素 lint 放進 overlay gate。
- 上游更新必須逐筆審查。
- 不回貢，除非維護者在當次對話明確同意。

## 2026-08-28：維護線直接推 main

**決定**：fork overlay 維護不再開功能分支。改完在本機跑 gate，通過後直接推 `origin/main`。遠端只留 `main`；`upstream/main` 只追蹤。

**理由**：這是單人維護 fork，分支與 PR 沒有第二審查者，只增加同步成本。上游 `CONTRIBUTING.md` 對產品貢獻仍要求開分支；那是給上游貢獻者的規則，本線 overlay 不跟。

**限制**：

- Dependabot 與外部 fork 仍可能開 PR，讀 diff 後再合併，不自動合併。
- 不推 `upstream`，不 force-push `main`。
- 不刪 `upstream` remote。

## 2026-08-28：產品 ci.yml 繼續在本 fork 跑

**決定**：不上游-only guard。overlay workflows 自己 pin SHA；產品 `ci.yml` 維持上游寫法。

**後續**：2026-08-28 審查可修項已 pin 產品 `ci.yml` 的 checkout／setup-python／setup-node SHA；指令字串仍不動。

## 2026-08-28：Pages 部署只留在官方 repo

**決定**：`pages.yml` 加上 `github.repository == 'cathrynlavery/diagram-design'`。

**理由**：GitHub Pages 是每 repo 一份。本 fork 預設沒開 Pages，每次推 `main` 都會紅。官方 gallery 屬於上游產品站，不是本線要複製的公開入口。

## 2026-08-28：fork gate 不跑產品 Playwright

**決定**：`tools/dev_check.ps1` 只驗 overlay Python。產品 e2e／像素 lint 留在上游 `ci.yml` 的 Ubuntu 3.12 job。

**理由**：Playwright 需要瀏覽器與較長時間；Cursor stop hook 會跑 `dev_check.ps1`。把像素 lint 放進 overlay gate 會讓每次結束都等完整產品 CI。

## 2026-08-28：現有上游 open PR／issue 不在建置當下逐筆審查

**決定**：`reviewed_through` 設為 fork 起點 `ac490fd1ac4b4014100f93e729cb4ad198700bd4`。不寫 `reviewed_pr_through`／`reviewed_issue_through`，避免把「還沒讀 diff」標成已審。

**理由**：本輪目標是開發環境。open PR（截至 #158）與 open issue 下次做上游審查時從最小編號開始看。

## 2026-08-28：overlay 提交不 bump 產品 plugin 版號

**決定**：`ci.yml` 的 `verify-plugin-package.py` 只在 `skills/`、plugin manifests、`commands/`、`prompts/` 有變時才跑。overlay 文件／Windows gate 提交不 bump `2.6.7`。

**理由**：上游把每一次 `main` 提交都當成發佈包變更。本線若跟著 bump，fork 的 marketplace 版號會無產品變更地領先上游。merge 上游時若這段被蓋掉，要把 skip 加回去。

## 2026-08-28：不要把產品 HTML／SVG 標成 git binary

**決定**：`.gitattributes` 不寫 `*.html binary`／`*.svg binary`。

**理由**：產品 CI 用 `git diff --ignore-space-at-eol` 核對 `build-icons.py` 產物。標成 binary 後該旗標失效，Ubuntu／macOS 把 regenerating 的 LF 與 blob 的空白差當成失敗。Windows job 碰巧綠，不是契約。

## 2026-08-28：審查可修項落地（不回貢）

**決定**：在本 fork 修完 REVIEW 裡還能改、且不改產品信任模型／身份契約的項：產品 `ci.yml`／`pages.yml` pin action SHA、`pages.yml` checkout 加 `persist-credentials: false`、script 結束標籤正則改成 `</script\b[^>]*>`（對齊 HTML parser 能接受的 junk）。不送上游。

**理由**：主人這次對話要求「可修的都修、先不考慮回貢」。plugin `homepage`、英文 README 作者 CTA、Mermaid `-->` 文法（CodeQL 誤報）仍屬產品契約，維持不改。

**限制**：

- 不翻英文 README、不把 Playwright 放進 overlay gate、不合併未讀的上游 PR。
- 不在 GitHub UI 關閉 CodeQL alert（修碼後等下次掃描）。
- 不 bump plugin 版號：本輪沒改 `skills/` 或 plugin manifests。


## 2026-08-29：上游檢查補上 PR 與 issue 兩個面向

**決定**：`tools/check_upstream_updates.py` 補上以 `--state all` 收集上游 PR／issue 的邏輯，
`upstream-check.yml` 補 `GH_TOKEN: ${{ github.token }}`，並新增 `tests/test_upstream_updates.py`。
**不**補 `reviewed_pr_through`／`reviewed_issue_through`。

**理由**：`docs/fork/UPSTREAM.md` 早就寫著「四個面向都要看」，但檢查器只讀 commit 水位，PR／issue
沒有程式在看，排程報告卻是綠的。把收集補上，那兩個面向才真的被排程檢查。水位不補，是因為 triage
真的還沒做——寫上數字會把未分類的待辦洗成已審查。

**代價（已知且刻意）**：缺水位＝0，所以每週的 upstream-check 會列出整份上游 PR／issue 清單並回
exit 1，在 triage 做完之前這支檢查是紅的。這是真實狀態，不是故障。

**觸發條件**：做完初次 triage、逐筆理由寫進本檔之後，才把水位寫進 baseline，紅燈才會消失。


## 2026-08-30：初次上游 triage 完成——合併 `b52a33b`，三個面向水位一起落地

先前 baseline 刻意留空 PR／issue 水位（「真的還沒逐筆讀」）。本輪做完，理由如下。

### commit 軸：合併上游唯一的新 commit `b52a33b`（#160）

`ac490fd` 之後上游只有一筆，44 檔 +6522（新增 line／scatter 圖表變體、style-guide 強化）。
依本檔的同步規則「可直接同步的提交用 merge」執行 `git merge`。

**衝突只有 `.github/workflows/ci.yml` 一處**，而且不是同一件事：上游新增
`Verify maintainer policy tracks package and CI truth` step，本 fork 有
`Detect packaged plugin path changes`（讓 overlay-only 提交不必動產品 plugin 版號）。
兩個 step 都保留。

**實查 overlay 沒有被蓋掉**：`pages.yml` 的 `github.repository == 'cathrynlavery/diagram-design'`
guard 兩處都在、README 頂部 fork overlay 在、`ci.yml` 的 plugin 版號 skip 在。
本 fork 對 `scripts/` 的三處強化（`</script\s*>` → `</script\b[^>]*>`，用來擋
`</script foo>` 這種收尾）也完整保留——它們與上游改的行不同，git 自動合併成功。

**驗證**：fork gate（compileall／ruff／pytest／連結）全綠，加上游六支產品驗證
`test-lint-a11y`／`lint-skin --all --baseline`／`verify-docs-sync`／`test-verify-motion`／
`test-plugin-package`／`test-maintainer-policy` 全部 exit 0。

### PR 軸：117 筆，水位推進到 163

| 分類 | 筆數 | 判定 |
| --- | --- | --- |
| MERGED | 65 | 已在 `upstream/main`。合併 `b52a33b` 之後本 fork 就在上游 tip，產品原始碼與上游逐位元組相同（唯一差異是上述三處強化），所以這 65 筆的內容**已經在本 fork 裡** |
| OPEN | 19 | 還不是上游狀態。本 fork 不 fork-ahead 產品（`FORK.md`：產品以上游為準） |
| **CLOSED 未合併** | **33** | 見下 |

**33 筆關閉未合併的判準**——這一類永遠不會經由 commit 軸抵達，所以不能用「等上游合併」帶過。
本 fork 的實際處境是：**產品原始碼與上游相同，沒有任何分歧的產品程式碼**。因此一個被上游拒收的
PR 在這裡不可能是在修「本 fork 才有的缺陷」——採用它等於製造與上游的分歧，而那正是 `FORK.md`
排除的。

**唯一該例外檢查的是 Windows-first／CJK 這一類**（本 fork 的主線環境與內容語言），實查那 33 筆
標題，只有兩筆落在這個範圍，而且**兩筆的內容都已經在本 fork 裡**：

| PR | 它加了什麼 | 合併後本 fork 的狀態 |
| --- | --- | --- |
| `#76` Fix/allow cjk font fallbacks | `ALLOWED_FONTS` 加 `hiragino sans`／`noto sans jp`／`yu gothic`／`noto sans mono cjk jp` | **四個全在** |
| `#86` add Korean label rules and Noto Sans KR | KR 字型族 | `noto sans kr`／`noto serif kr`／`apple sd gothic neo`／`malgun gothic`／`noto sans mono cjk kr` **全在** |

其餘 31 筆是新圖表型別提案（`#92`–`#103` 等）、工具提案（`#18`／`#27`／`#132`）、文件與早期
分支整併——都是上游的產品策展決定，不是本 fork 的缺陷。

**觸發條件**：本 fork 哪天開始維護分歧的產品程式碼（目前沒有），或出現只在 Windows 上發生、
而上游拒收的修正，就要回來重讀這 31 筆。

### issue 軸：水位推進到最大編號

上游 issue 是產品的功能請求與缺陷回報（新圖表型別、palette 對比、PowerPoint SVG 匯出…）。
與 PR 同理：本 fork 產品碼與上游相同，這些缺陷若成立是**上游產品的缺陷**，修正會經由 commit 軸
抵達。本 fork 沒有可獨立引用的內容。

## 2026-09-13：上游第二輪 triage 與同步（合併 `8d8b299`，ADR 0009 落地，繁中與 Waterfall/Excalidraw 導入）

### commit 軸：合併上游 27 個 commit 至 `8d8b299`（版本 2.6.22）

1. **重大功能更新**：
   - **繁體中文支援**（`#186` / `#196`）：正式引入 Noto Sans TC / Noto Serif TC，新增繁體中文標籤規則與 SVG 匯出字型 `@import` 對齊。
   - **Waterfall 瀑布圖**（`#191`）：新增第 40 種核心視覺圖表（含 dark/full 變體、驗證器與 ADR 0011）。
   - **Excalidraw 匯入**（`#192`）：支援 Excalidraw 檔案解析並以編輯級樣式重繪。
   - **區塊分解語意模式**（`#169`）：新增 Traceable block decomposition 模式與 ADR 0010。
   - **PowerPoint SVG 匯出相容性**（`#151`）：normalize rgba()/transparent 避免匯入 PowerPoint 時黑色塊問題。
   - **強韌性優化**：修復 doctor（#201）、self-check（#205）與 plugin 描述長度（#216）。

2. **版本發布機制變革（ADR 0009）與 fork overlay 調整**：
   - 上游將版本 bump 機制由原本「PR 必須自帶版號更新」轉為「PR 內嚴格禁止更動版號（`--require-no-bump`），merge 到 main 後由 `auto-bump.yml` 自動遞增並發布」。
   - **fork overlay 對齊**：
     - 在 `.github/workflows/ci.yml` 採用上游的新版號檢查機制（main 僅檢查 `--current-only` 一致性，PR 檢查 `--require-no-bump`），完全自然相容本 fork 的 overlay 提交。
     - 在 `.github/workflows/auto-bump.yml` 加入 `if: github.repository == 'cathrynlavery/diagram-design'` 官方 repo 專屬 guard，並在 `tests/test_fork_overlay.py` 中納入 `GATED_WORKFLOWS` 門禁保護，避免 fork 嘗試進行自動發布。

3. **Windows 11 原生環境缺陷修復**：
   - 修復 `tools/check_upstream_updates.py` 在 Windows 原生控制台（CP950 編碼）下遇泰文或特殊字元輸出引發的 `UnicodeEncodeError`（加入 `sys.stdout.reconfigure(encoding="utf-8", errors="replace")`）。

### PR 軸：水位推進至 #222（新增 34 筆）

34 筆新 PR 經逐筆審查：
- **MERGED**（13 筆）：全部隨 commit 軸合併落地。
- **OPEN**（17 筆）：包括 #219（Model architecture 圖表）、#221（西里爾字母支援）、#217（A3 橫向尺寸預設）等，遵照 fork 原則不提早 fork-ahead，留待上游合併。
- **CLOSED 未合併**（4 筆）：#184（泰文手冊）、#204（非功能性提交）、#164（未採納之 Heatmap 方案，改為獨立設計）、#177/#178（外部服務重複 issue）。無 Windows-first 或 CJK 相關未被採納的必要修復。

### issue 軸：水位推進至 #220（新增 25 筆）

25 筆新 issue 經審查：
- #175（繁體中文支援）、#187（Waterfall）、#188（Excalidraw）、#151（PPT 匯出）、#208（Cowork 描述上限）均已隨上述 PR 修復並合併。
- 其餘 open issue 維持追蹤。

## 2026-09-13：代碼審查缺陷修復、優質上游 PR 採納與標籤整頓（PR #210, #222, #212, Issue #202/#203）

### 1. 代碼審查與程式碼品質修復
- **`skills/diagram-design/scripts/drawio_extract.py`**：修復 `F821` 缺陷，補充 `from typing import NoReturn`，修正 `_fail` 函式的回傳型別註解。
- **`scripts/fix-mojibake.py`**：修復 `F541` 缺陷，移除無佔位符的冗餘 `f-string` 前綴。
- **`scripts/verify-doctor.py`**：修復 `F401` 缺陷，移除未使用的 `import os`。
- **`tools/dev_check.ps1`**：擴大本機 fork gate 檢查範疇，將 `scripts/` 與 `skills/diagram-design/scripts/` 納入 `compileall` 與 `ruff (E9+F)` 檢查清單，確保後續腳本變更均受型別與語法安全保護。

### 2. 優質上游修正提早採納（非新圖表型別，純語法解析/文件一致性修復）
遵照 `FORK.md` 原則，本 fork 不 fork-ahead 引入尚未拍板的新圖表型別（如 PR #219），但針對無爭議的 parser bugfix 與文件編號一致性予以提前採用：
- **採納 PR #210（修復 Issue #209）**：Mermaid 緊湊虛線箭頭標籤允許帶空格語法（`A-.label with space.->B`）。修改 `skills/diagram-design/scripts/mermaid_extract.py` 並於 `scripts/verify-mermaid-import.py` 增加迴歸驗證測試。
- **採納 PR #222（修復 Issue #213）**：修復 `skills/diagram-design/assets/index.html` 藝廊標籤頁序號不連續問題（Waterfall 54 -> 20, Line 20 -> 21, ..., Excalidraw 55 -> 52）。並同步於 `scripts/verify-docs-sync.py` 增加連續性驗證器與 `scripts/test-verify-docs-sync.py` 單元測試。
- **採納 PR #212（修復 Issue #211）**：移除 `README.md` 寫死的 "39 visual types" 舊計數，改為引用 `SKILL.md §3`；並將 `README.md` 納入 `scripts/verify-docs-sync.py` 的 `COUNT_SURFACES`，防止未來再度出現硬編碼過期數字。
- **修復 Issue #202 / #203**：在 `skills/diagram-design/references/export.md` 中補充帶有 class-based 樣式（如 `.station`, `.ring`）與 `:root` 變數之圖表在獨立匯出 SVG 時的 CSS 內聯與命名空間避免碰撞指引，防止在 PPT/向量工具中呈現黑塊。

### 3. Git 標籤衛生整頓（只保留最新 tag）
- 檢查本機與遠端 `origin`（`SanHsien/diagram-design`）標籤，確認無舊版本殘留標籤。
- 建立並推播當前最新產品版號標籤 `v2.6.22` 至 `origin`，確保遠端僅保留單一最新 tag。



## 2026-09-30：第三輪上游審查（commit 至 57148ac、PR 至 #263、issue 至 #262）

本 fork 的產品檔與上游一致（歷史已壓縮，無共同祖先，不能 merge），因此只能 `cherry-pick -x`。基準代表已審查，不代表全部合併。

### commit 軸（48 筆）

- **採用（4 筆，cherry-pick -x，各自的 verify 腳本通過）**：#224 雙向箭頭環偵測（excalidraw）、#223 巢狀座標解析（drawio）、#230 slopegraph／ridgeline／bubble 標記解析、#260 motion 只讀根 svg 的 title/desc。
- **採用待辦（adoption pending: 與本 fork 已提早採納的 #210/#212/#222 衝突或牽動整批產品檔）**：#258 Mermaid 語句長度上限（`mermaid_extract.py` 衝突）；#235 SVG 匯出 CSS／defs 命名空間（取代本 fork 的 #202/#203 export.md 段落，需連同 ci.yml、政策檔一起同步）；#245 模板 scroller、#256 SKILL.md LF 與位元組上限、#259 SKILL.md 拆分、#253 截圖 hash、#167 skill guard、#261 政策由 ci.yml 推導、#255 版本比對 CI、#182/#221/#248 文件與字型規格（各自改動 SKILL.md、README、verify-docs-sync 或截圖，需整批同步並跑上游 Playwright 閘門，本機無法驗證）。觸發條件：下次整批同步產品檔時一併處理。
- **新圖表型別／功能，不 fork-ahead**：#228 lifecycle、#231 marimekko、#140 streamgraph、#164 heatmap、#248 A3 預設、#212 後續 README 計數閘門（README 計數已於前輪處理）。留待上游穩定後整批同步。
- **不適用（歸組）**：24 筆 `chore(release): bump plugin manifests`（2.6.23 至 2.6.46）、#263 hero 圖與 social preview（上游宣傳素材）、#255／#261 純 CI 與政策。

### PR 軸（26 筆，#223 至 #263）

- MERGED 16 筆：隨 commit 軸處理，見上。
- OPEN 3 筆（#241 architecture delta、#240 文字度量文件、#249 簡體中文 Noto 字型）：不 fork-ahead；#249 屬 CJK 類，觸發條件為上游合併後與整批同步一起採用。
- CLOSED 未合併 5 筆：#225 測試 PR、#232（README 計數，已由 #212 涵蓋）、#234（Mermaid 空白標籤，已由 #210 涵蓋）、#239（A3，被 #248 取代）、#243（LM Studio 離線 runner，上游專屬功能）。無 Windows-first 缺陷。

### issue 軸（14 筆，#226 至 #262）

- 對應上述功能／修正的追蹤項：#226/#227/#229/#250/#251/#252 功能請求（不採用）、#237/#246 位元組上限與 CRLF（待辦 #256；本 fork 在 Windows 上，觸發條件為同步 SKILL.md 時重驗）、#238/#247 截圖過期（待辦 #253）、#244 手機版模板（待辦 #245）、#254 RTL 支援（功能請求）、#262 無人值守政策（提案）、#242 感謝訊息（不適用）。

### 上游分支

- `repo-sweet-maintainer`：上游維護者工作分支（lifecycle #228 的後續，已隨 #228 合併），不適用。


## 2026-10-25：第四輪上游審查（commit 至 0b9b10c、PR 至 #472、issue 至 #476），整批同步

09-30 條目的「採用待辦」觸發條件是「下次整批同步產品檔」，本輪即該次。上游這段有 170 個 commit、152 個 PR、61 個 issue；fork 的 `fork-maintenance`／`Upstream check` 也因此紅。

### 做法

本 fork 歷史已壓縮、與上游無共同祖先（`git merge-base HEAD upstream/main` 無輸出），`git merge upstream/main` 不可行；也**不**用 `--allow-unrelated-histories` 把上游 377 個 commit 接回來，那會推翻壓縮決定。改成：以 `upstream/main` 樹為底，放回 fork 專屬檔，再把覆蓋層逐項重套，單親 commit 推 `origin/main`。

覆蓋層重套清單（以 `git diff 57148ac HEAD` 為準，只重套刻意的部分；落後上游的部分一律取上游）：

| 檔案 | 處理 |
| --- | --- |
| `README.md`／`CONTRIBUTING.md`／`SECURITY.md`／`CODE_OF_CONDUCT.md`／`.github/PULL_REQUEST_TEMPLATE.md` | 取上游正文，頂部 fork overlay 放回；README 的 Changelog 連結改指上游（上游新增的 `CHANGELOG.md` 與本 fork 同名，保留本 fork 維護史） |
| `.github/workflows/pages.yml`／`auto-bump.yml` | 取上游（已全數 SHA 釘版），加回 `github.repository == 'cathrynlavery/diagram-design'` 閘門 |
| `.github/workflows/ci.yml` | 取上游，不加任何 guard（`test_product_ci_is_not_official_repo_only`） |
| `.github/ISSUE_TEMPLATE/config.yml`、`.gitattributes`、`.gitignore` | fork 版／上游規則加 fork 規則 |
| `AGENTS.md` | 保留本檔；上游同名新檔的「新增型別清單」併入新章節；型別計數 39→45 |

上游新增檔的取捨：`CLAUDE.md`（`@AGENTS.md` 匯入行）不收，repo 只用 `AGENTS.md`；`.github/CODEOWNERS`（`* @cathrynlavery`）與 `.github/FUNDING.yml`（作者贊助按鈕）屬上游作者，不收；`.github/workflows/ci-configuration.yml`（zizmor 稽核 `.github/**`）收；`.maintainer-policy.json`、`.qoder-plugin/`、`PRIVACY.md` 隨產品樹收。

### 本 fork 對上游的分歧（產品碼 5 組 8 個檔，加 1 項設定；皆未回貢）

1. `scripts/lint-skin.py`、`scripts/test-verify-motion.py`、`scripts/test-lint-a11y.py`、`scripts/test-export-wait.py`（後者是本輪上游新檔，CodeQL `py/bad-tag-filter`）：`</script\s*>` → `</script\b[^>]*>`（08-28 起；上游至 0b9b10c 仍是 `\s*`）。
2. `scripts/plugin_version_history.py`：錯誤訊息的路徑改 `as_posix()`。Windows 上印成 `.codex-plugin\plugin.json`，`scripts/test-plugin-package.py` 比對正斜線而失敗。
3. `scripts/test-verify-doctor.py`：`tasklist` 輸出加 `errors="replace"`。繁中 Windows 的 `tasklist` 是 cp950，`PYTHONUTF8=1`（本 fork 文件要求設的）下以 UTF-8 解碼會丟 `UnicodeDecodeError`，`stdout` 變 `None`。
4. `scripts/verify-excalidraw-import.py`：迴圈變數 `secret` → `canary`（PR #1，擋 CodeQL `py/clear-text-logging-sensitive-data`）。壓縮後的歷史裡這筆在 squash commit 內，第一次同步誤取上游而漏掉，後由 main 上的 code scanning 告警 #5 發現並補回。
5. `pyproject.toml` 的 `per-file-ignores`：上游 4 個檔有 5 個 pyflakes 發現（`F841`、`F541`、`F811`×2、`F821` 的 `NoReturn` 只用在註解），產品檔保持與上游逐位元組相同，改在設定檔記錄；上游修掉就刪該行。

PLAYBOOK §2 判準六的表格寫 `diagram-design` 分歧產品檔為 0，這是 08-28 之前的狀態；實際上第 1 項早就存在。

### commit 軸（170 筆）

全採，隨樹同步（沒有逐筆略過）。其中 74 筆 `chore(release): bump plugin manifests`、8 筆 merge、其餘為修正與新型別（architecture delta／containment、service blueprint、axonometric plan／exploded、heatmap、marimekko、streamgraph、lifecycle、steps 以外的已合併項目等），型別計數 39→45（`VISUAL_TYPE_COUNT = 45`）。09-30 列的「採用待辦」（#258、#235、#245、#256、#259、#253、#167、#261、#255、#182、#221、#248）與「新圖表型別，不 fork-ahead」（#228、#231、#140、#164）全部隨此次同步收齊。

### PR 軸（152 筆，#264 至 #472）

- MERGED 70 筆：70 筆編號全部出現在已同步的 commit 紀錄裡（腳本比對 `git log 57148ac..upstream/main` 的 `#N`，缺 0 筆）。
- CLOSED 未合併 56 筆、OPEN 26 筆：本 fork 產品碼 = 上游 + 上列 1–3 的分歧，被上游拒收或未合併的 PR 不可能在修「只有本 fork 才有的缺陷」（判準六），只查 Windows／CJK 類。以 `windows|cp950|crlf|backslash|utf-?8|unicode|cjk|chinese|japanese|noto|mojibake|powershell|encoding` 掃標題與內文，命中：
  - **#465（OPEN）** `test-verify-docs-sync` 在 CRLF 檢出下失敗：Windows 類，影響本機（`core.autocrlf=true`）檢出，不影響 CI。本輪用 LF 檢出驗證；觸發條件：上游合併後隨整批同步採用，或 fork 的 `dev_check.ps1` 開始跑產品測試時。
  - **#371／#389／#390／#391（CLOSED）** Mermaid 的 Unicode 識別字（CJK 類）：已由 #410 併入。實測 `mermaid_extract.py`：`erDiagram` 的「客戶／訂單／孤立實體」三個實體與「待機 : 等待輸入」的狀態描述都保留（見 REVIEW 證據）。
  - **#301（CLOSED）** doctor 的 Playwright 探測：由 #348 併入；`verify-doctor.py` 已不依賴 `playwright.__version__`。
  - 其餘命中（#472、#458、#440、#433、#335、#315）是文件／文法中的關鍵字，不是 Windows 或 CJK 缺陷。

### issue 軸（61 筆，#263 至 #476；52 CLOSED／9 OPEN）

Windows／CJK 類：#438 日文兩行標籤（由 #439 修）、#401 draw.io `--out` 無法寫入（#413）、#298 PNG 檔名含 `#`／`%`（#348）、#407／#429 SVG 匯出（#414／#432），皆已在同步的樹內。OPEN 9 筆（含 #463、#473 Mermaid 摘要與連字號節點）是上游缺陷，與本 fork 相同，等上游修。

### 上游分支

71 條上游分支，57 條尚未併入 `upstream/main`；它們是 PR 工作分支，PR 軸已涵蓋，不另列。

### 其他

- 依賴新鮮度：`ruff>=0.16` 對 PyPI 的 0.17.2。fork 的 gate 只選 `E9,F`，兩個版本行為相同，下限是相容性承諾，故在宣告行寫 `# freshness-hold:`，沒有調高下限。
- 本機驗證沒跑到的項目（沒裝 Playwright 瀏覽器）：`lint-render.py`、`verify-excalidraw-import.py` 與其測試、`test-export-wait.py`，交給 CI 的 Ubuntu／Windows job。

### 同日補記：Pillow 與告警

- 同步帶進上游的 `.github/ci/python/uv.lock`（`pillow==12.1.1`），Dependabot 立刻回報 118 筆 Pillow 告警（59 個 GHSA，pyproject 與 uv.lock 兩個 manifest 各一份；修補版皆 ≤13.0.0，含 critical），且 Dependabot 的 uv 安全更新工作以 `Bad Request` 失敗、開不出 PR。依 PLAYBOOK §1，安全理由可以調高：`pyproject.toml` 與 `uv.lock` 改 `pillow==13.0.0`（`uv lock --upgrade-package`），`CONTRIBUTING.md` 的兩處版本字樣同步；`test-build-readme-thumbs.py` 與 `build-readme-thumbs.py --check` 在 13.0.0 下通過（46 張縮圖）。
- 同步前沒查「上游新增的依賴鎖檔會帶進哪些告警」。下次整批同步後先查 `dependabot/alerts` 與 `code-scanning/alerts`。
- code scanning #6（`mermaid_extract.py` 的箭頭正則被 `py/bad-tag-filter` 當成 HTML 標籤過濾）是誤報：該正則比對 Mermaid 連線運算子，不是 HTML。以 `false positive` dismiss 並附此說明。

## 2026-10-26：第五輪上游審查（commit 至 10cfad6、PR 至 #483、issue 至 #482）

上一輪水位 `0b9b10c` 之後上游又進 16 個 commit（8 筆 `chore(release)` 版號 bump、8 筆修正）、6 個 PR（#477–#481、#483）、1 個 issue（#482）。判準八檢查：對 `0b9b10c..10cfad6` 與 #478／#479／#481／#483 目前的 head diff 掃隱藏內容（行內 40 字元以上空白後接內容、`eval`／`new Function`／`globalThis`、100 字元以上 base64 樣式、500 字元以上單行），只命中 `import-mermaid.md` 一行 600+ 字元的文件說明段落（純文字，無程式），其餘 0 筆。

### commit 軸（16 筆）全採
以 `git diff 0b9b10c upstream/main` 套用，只排除上游 `CHANGELOG.md` 一行（本 fork 的 `CHANGELOG.md` 是自己的維護史）。涵蓋：#440 self-check 拒收提前結束的文件（`self_check.py`＋測試）、#458 Mermaid flowchart 邊 ID、#470 heatmap 引號內的 `>`、#471 計入被丟棄的 config 指令、#472 保留 sequence autonumber、#464／#480 文件修正、#477 ci.yml 的 setup-python 註解、ci.yml 新增 `Verify Mermaid import` 步驟、plugin manifests 2.6.120→2.6.128。

### PR 軸
| PR | 狀態 | 結論與證據 |
|---|---|---|
| #477、#480 | MERGED | 已在 commit 軸 |
| #479 `0b7c5be` | OPEN | **採（移植）**。缺陷在本 fork 存在：`flowchart LR\n  user-profile\n` 以 base 的 `mermaid_extract.py` 執行得 `malformed edge at line 2`（連字號節點 id 被當成壞掉的邊），改後得 1 個節點（連同 `A --> B` 的測試案例為 3 個）。`_edge_operators` 的 x／o 箭頭改為需兩個以上連線字元、`_parse_flowchart` 的 `-.` 補跳脫並擋 `-x`／`=o` 單字元連線。與已同步的 #458 在 `verify-mermaid-import.py`、`import-mermaid.md` 有相鄰衝突，兩邊都保留手動合併；`verify-mermaid-import.py` 全綠 |
| #478 `d447c72` | OPEN | 不單獨採：改的是 #479 同一行（`-.` → `-\.`），#479 為超集 |
| #483 `f395d28` | OPEN | **採**，對應 issue #482。`example-high-level-vertical.html` 兩則註解的 `color override:` 改寫，加入 `scripts/test-install-scan.py`（複製 Hermes 的 `html_comment_injection` 規則掃整個 skill，287 檔 0 命中）與 CI／CONTRIBUTING／`.maintainer-policy.json` 登記。排除其 `CHANGELOG.md` 行 |
| #481 `188e4b9` | OPEN | **延後**。新增 `arrow-focal` marker 並把三個 DP integration 範例的 primary 連線改用它；`focal_accent` 預設等於 `accent`，預設輸出視覺不變，只有自訂 `focal_accent` 時才有差。動到 3 個範例 HTML 與 type 規格（5→6 個 marker），會牽動螢幕截圖與規格計數驗證。觸發條件：上游合併後隨下次同步採用，或本 fork 開始使用自訂 `focal_accent` |

### issue 軸
#482（Hermes 安裝被 `html_comment_injection` 誤判擋下）：由 #483 處理。#475（primary connector 的 marker 恆為 `accent`）：與 #481 同一缺陷，一併延後。

### 驗證
`verify-mermaid-import.py`、`test-self-check.py`、`test-verify-heatmap.py`、`verify-heatmap.py`、`verify-docs-sync.py`、`test-lint-a11y.py`、`test-plugin-package.py`、`test-install-scan.py`、`lint-skin.py --all --baseline`、`pytest tests` 全綠。`test-verify-docs-sync.py` 在本機 CRLF 檢出下失敗，base 上同樣失敗（上游 #465，已知，見第四輪）。沒裝 Playwright 瀏覽器，像素類檢查交給 CI。


## 2026-10-28：第六輪上游審查（commit 至 0cf73c3、PR 至 #486、issue 至 #489）

上一輪水位 `10cfad6` 之後上游進 16 個 commit（8 筆 `chore(release)` 版號 bump 2.6.129 至 2.6.136、8 筆修正或功能）、2 個 PR（#484、#486）、4 個 issue（#485、#487、#488、#489）。`Upstream check` 紅燈即由這些而來。

判準六先驗證：`git diff 10cfad6 HEAD` 顯示本 fork 相對上一輪水位的產品碼分歧仍是上列 5 組（`</script\b`、`as_posix()`、`tasklist` 的 `errors="replace"`、`canary` 改名、`pyproject.toml` 的 `per-file-ignores`）加上第五輪移植的 #479（`mermaid_extract.py`、`verify-mermaid-import.py`、`import-mermaid.md`）。本輪上游只動 `scripts/`、`skills/diagram-design/` 下的另一批檔案，與這些分歧不重疊，所以 PR／issue 走結構性論證，只查 Windows／CJK 類。

判準八：對 `10cfad6..0cf73c3` 的整份 diff、以及 #478／#479／#481／#486 目前 head 的 diff，掃行內 40 字元以上空白後接內容、`eval`／`new Function`／`globalThis`／`atob`／`fromCharCode`、100 字元以上 base64 樣式、500 字元以上單行。命中的 6 行全是文件或 manifest 說明文字（`.codex-plugin/plugin.json` 的 longDescription、`CONTRIBUTING.md` 與 `SKILL.md` 的描述、三個 reference 文件段落），另有 PNG 二進位區塊；新增的 `verify-box-plot.py`、`test-verify-box-plot.py` 對 `subprocess`／`socket`／`urllib`／`exec`／`eval` 掃描，只有測試以 `subprocess.run` 跑隨附範例。#481 的 head 自上一輪看過的 `188e4b9` 變成 `2ce275a8e7`（有新 commit），已對目前 head 重掃，0 命中。

### commit 軸（16 筆）全採
以 `git diff 10cfad6 upstream/main` 做 3-way 套用，排除上游 `CHANGELOG.md` 一行（本 fork 的 `CHANGELOG.md` 是自己的維護史），43 個檔中沒有衝突。

| 上游 commit | 內容 | 本 fork 處理 |
|---|---|---|
| `3fdf8c2` #483 | 重寫會被 Hermes `html_comment_injection` 擋下的註解，新增 `scripts/test-install-scan.py` | 第五輪已移植未合併版（head `f395d28`）。上游合併版與 head 相同；`ci.yml`、`.maintainer-policy.json`、`scripts/test-install-scan.py`、`example-high-level-vertical.html` 現在與上游逐位元組相同，第五輪「分歧清單新增」中這四個檔的段落作廢 |
| `84886eb` #469 | Excalidraw 匯入回報最外層群組 | 採。`verify-excalidraw-import.py` 的 `canary` 改名保留（分歧第 4 項） |
| `17686b9` #468 | draw.io 標籤保留角括號 | 採 |
| `7bf9445` #435 | 散佈圖新增 box plot 變體（`verify-box-plot.py` 1705 行、測試 144 案、3 個範例） | 採。它是 `scatter` 的變體，型別計數維持 45（`verify-docs-sync.py` 通過）。`verify-box-plot.py --all` 通過 |
| `1677a5c` #481 | DP integration 的 primary 連線改用 `focal_accent` 箭頭 | 採，第五輪「延後」的觸發條件（上游合併）已成立。同時收掉 issue #475 |
| `fbdbd83` #465 | `test-verify-docs-sync` 在 CRLF 檢出下比對換行 | 採。這是第四輪點名的 Windows 類項目：本 worktree `core.autocrlf=true`，`test-verify-docs-sync.py` 現在通過（第五輪在同一環境失敗） |
| `d39a365` #484 | `verify-geometry` 讀單引號 SVG 屬性 | 採 |
| `0b5b3bc` #467 | `verify-exploded` 拒絕投影幾何上的 CSS transform | 採 |
| 8 筆 `chore(release)` | 外掛 manifests 2.6.129 至 2.6.136 | 採 |

### PR 軸
| PR | 狀態 | 結論與證據 |
|---|---|---|
| #484、#481、#483、#465 | MERGED | 已在 commit 軸 |
| #486 `0eb47d9482`（jolinin） | OPEN | **延後，並以 `monitored` 釘住**。改 `export_svg.py`（`normalize_html_entities` 加數字字元參照，+67／-9，含 README 與 `export.md`）。缺陷在本 fork 存在，實測 `export_svg_document` 對 `&#128;` 得 `\x80`（瀏覽器是 `€`），`&#65z`（無分號）直接以 XML 不合法報錯；但範圍窄：CJK 的 `&#20013;`、`&#x4E2D;` 都正確得 `中`，所以不屬於 CJK 類；受影響的只有 U+0080 至 U+009F 與無分號寫法。本 fork 的 skill 範例、文件不含這類參照（grep `&#(x8x|1[2-5]x)` 只命中 `export_svg.py` 與其測試自身）。作者是外部貢獻者、PR 未經上游維護者審過，且 67 行改寫一個 regex 狀態機，邏輯尚未穩定。觸發條件：上游合併、或 head 變動（`monitored` 會報）、或本 fork 遇到實際輸出 `&#12x;` 的圖 |
| #479 `0b7c5be522` | OPEN | 維持第五輪「採（移植）」。上游 head 未動；本 fork 的移植仍在（`mermaid_extract.py`），套用本輪 diff 時無衝突。補上 `monitored` 釘住，上游合併或改 head 時報告會提醒（上一輪沒有釘，等於合併後無人通知） |
| #478 `d447c72ba1` | OPEN | 維持「不單獨採」（#479 的超集）；同樣釘住 |

### issue 軸
| Issue | 狀態 | 結論與證據 |
|---|---|---|
| #485 | CLOSED（not planned，作者 thegodlovestome-dev） | 標題「好」、內文空白，上游維護者以「沒有描述」關閉。無可行動內容，不引進 |
| #487 | OPEN（cathrynlavery） | `verify-box-plot.py` 的 8 類剩餘漏洞（隱藏標籤、`stroke="none"` 的中位線、CSS 動畫結尾 opacity 0、布林屬性、其他色彩記法、`+`／`~` 選擇器等）。對象是本輪才進來的新檢查器，缺陷與本 fork 相同（逐位元組同上游），非 Windows／CJK 類，且上游已有人認領第 2 項（Ethereal49）。等上游修；觸發條件：`verify-box-plot.py` 在上游有 commit 時隨整批同步取得 |
| #488 Requirement traceability 型別提案、#489 Event modeling 型別提案 | CLOSED（not planned，YalcinkayaE，同日關閉） | 新圖表型別提案，上游已拒收；新增型別是上游策展範圍（比照第四輪「新圖表型別，不 fork-ahead」），不引進 |

### 驗證
`verify-docs-sync.py`、`test-verify-docs-sync.py`、`test-verify-box-plot.py`（144 案）、`test-verify-geometry.py`、`verify-geometry.py --all`（220 檔 0 finding）、`test-verify-exploded.py`、`verify-exploded.py --all`、`test-install-scan.py`（290 檔）、`test-maintainer-policy.py`、`test-verify-beeswarm.py`、`test-plugin-package.py`、`verify-drawio-import.py`、`verify-mermaid-import.py`、`verify-screenshot-freshness.py`（45 個來源）、`lint-skin.py --all --baseline`（0 finding）、`test-export-svg-standalone.py`、`verify-box-plot.py --all` 全綠。`verify-excalidraw-import.py` 的邏輯段全過，最後的瀏覽器渲染段因本機沒裝 Playwright Chromium 失敗（與第四、五輪相同），交 CI。

## 2026-11-02：第七輪上游審查（commit 無新增、PR 至 #500、issue 至 #500）

上游 `main` 仍在 `0cf73c3`（commit 軸 0 筆）。紅燈來自 8 個新 PR（#490、#491、#492、#494、#495、#496、#498、#499，全 OPEN）、3 個新 issue（#493、#497、#500），以及 monitored #478 的 head 漂移（`d447c72` → `dde075d`）。

判準六：`git diff upstream/main HEAD --stat -- skills scripts` 只有 #479 移植與五組既有分歧，所以 PR 走結構性論證，只查 Windows／CJK 類，再逐筆確認缺陷是否在本 fork 存在。判準八：8 個 PR 與 #478 目前 head 的整份 diff 掃 40 字元以上空白後接內容、`eval`／`new Function`／`globalThis`／`atob`／`fromCharCode`、100 字元以上 base64、500 字元以上單行。命中只有 #490 的兩行測試字串（`stroke-width="1.5" stroke-opacity="0"`）與 #491／#492／#498 的 manifest 或文件說明長句，無隱藏程式。

### PR 軸
| PR | 結論與證據 |
|---|---|
| #496 `4b4ee238d0`（Plastic-time，+53/-2） | **採（移植）**，屬 CJK 類。實測缺陷在本 fork：`excalidraw_extract.py` 對 `text:"資料庫伺\n服器"`、`originalText:"資料庫伺服器"` 的容器標籤輸出 `資料庫伺 · 服器`（Excalidraw 依方塊寬度對 CJK 逐字折行）。改為優先讀 `originalText`，無則退回 `text`；補 `check_wrapped_text`。 |
| #495 `9b5d6e61c5`（Plastic-time，+18/-1） | **採（手動移植）**。實測 `A -..-> B` 在本 fork 得 `malformed edge at line 2`。上游 diff 與第五輪移植的 #479 在同一條正則相鄰衝突，沒照抄：在本 fork 已含 #479 的正則（`mermaid_extract.py:746`）上把兩處 `\.` 改 `\.+`，並保留 #479 的 `{2,}` 設計；測試案例照抄。 |
| #494 `2627001b5b`（Plastic-time，+50/-1） | **採**。`classify_shape` 用 `raw.startswith(key)`，`tableRow` 因前綴 `table` 被歸為 table；改為先比完全相等再比前綴。diff 與本 fork 的 `drawio_extract.py` 乾淨套用，補 `check_table_rows`。 |
| #478 `dde075ddd3` | 維持「不單獨採」。新 head（+24/-1）在 #479 的 `-\.` 之上加 `elif` 後備：長得像連線卻不是節點的行（`A- >B`）報 `malformed edge` 而非默默丟棄，並多一個測試。屬輸入驗證強化、非本 fork 的 Windows／CJK 類，且與 #479 同檔相鄰；重新釘到新 head，上游合併後以上游為準。 |
| #490 `e5ef76de24`（+182/-3） | 延後並釘住。`verify-box-plot.py` 拒絕「繪製後什麼都不畫」的標記，對應 issue #487 列出的檢查器漏洞；是上游新檢查器的補強，本 fork 無依賴它的流程。觸發條件：上游合併。 |
| #491 `5286cb21ff`、#492 `dee4f4ee50`（+705／+496） | 不採、釘住。新增 requirement diagram、event modeling 兩個圖表型別；對應 #488／#489 上游已以 not planned 關閉（見第六輪），型別新增是上游策展範圍。動到五份外掛 manifest、`ci.yml`、`verify-docs-sync.py`，型別計數會變。觸發條件：上游合併才跟。 |
| #498 `944b5e7395`（+4053/-2） | 不採、釘住。新增 `--simplediagrams` 匯出（新腳本約 4000 行、改 SKILL.md、CI），超過小改範圍且為功能而非修正，也不屬 Windows／CJK 類。觸發條件：上游合併且維護者有使用 SimpleDiagrams。 |
| #499（dependabot，+6/-6） | 不採。只升 `.github/workflows` 的 action 版本；本 fork 有自己的 `dependency-freshness.yml` 與 dependabot 設定，上游的 action 釘版不直接照搬。 |

### issue 軸
| Issue | 結論與證據 |
|---|---|
| #493 節點可拖曳 | 不處理。功能請求，輸出為靜態 HTML + SVG；上游未回應。 |
| #497 更多內建視覺皮膚 | 不處理。功能請求，皮膚屬上游策展的設計系統；本 fork 的 `references/style-guide.md` 未偏離上游。 |
| #500 ERD 圖表 | 不處理。新圖表型別請求，同第六輪 #488／#489 處理。 |

### 本輪移植的尚未合併內容
`excalidraw_extract.py`（#496）、`drawio_extract.py`（#494）、`mermaid_extract.py`（#495）與對應 `verify-*-import.py` 現在含上游**尚未合併**的 PR。上游合併（或改採不同修法）後下次同步會有衝突，屆時以上游版本為準並刪除本段。#494、#495、#496 與 #490、#491、#492、#498 都以 `monitored` 釘在審過的 head。

Baseline 推進：`reviewed_pr_through` → 500、`reviewed_issue_through` → 500（`reviewed_through` 仍是 `0cf73c3`，上游沒有新 commit）；#478 重釘 `dde075d`。

## 2026-11-04：第八輪上游審查（commit 至 f24d98b、PR 至 #505、issue 至 #505）

上一輪水位 `0cf73c3` 之後上游進 10 個 commit（5 筆 `chore(release)` 版號 bump 2.6.137 至 2.6.141、3 筆合併第七輪已移植的 #494／#495／#496、#502 listing URL、#501 ADR 0017）、4 個新 PR（#501、#502、#504、#505）、1 個新 issue（#503），以及 monitored 的 #490 head 漂移、#494／#495／#496 轉為 closed（已合併）。`Upstream check` 紅燈即由這些而來。

判準六：`git diff HEAD upstream/main -- skills scripts` 只剩 #479 移植（`mermaid_extract.py` 正則與 `check_hyphenated_node_ids`）與五組既有分歧（`</script\b`、`as_posix()`、`errors="replace"`、`canary` 改名、`per-file-ignores`，見 2026-10-25）；#494／#495／#496 的合併版與本 fork 移植逐位元組相同（`drawio_extract.py`、`excalidraw_extract.py` 無差異）。判準八：`0cf73c3..f24d98b` 整份 diff、#504、#505 與 #490 目前 head 的 diff 掃同樣樣式，命中只有 #490 兩行測試字串（`stroke-opacity="0"`、`calc(1px + 1px)`），無隱藏程式。

### commit 軸（10 筆）全採
| 上游 commit | 內容 | 本 fork 處理 |
|---|---|---|
| `88028a8` #494、`81c6301` #495、`5928455` #496 | 第七輪已移植的匯入修正 | 已在本 fork，內容相同；第七輪「本輪移植的尚未合併內容」一段作廢（`mermaid_extract.py` 與上游的差異只剩 #479） |
| `790e801` #502 | `.codex-plugin/plugin.json` 加 `supportURL`、`termsOfServiceURL` | 採。manifest 以上游為準，URL 指向上游 repo 是原作者的 listing 資訊 |
| `eb1fded` #501 | 新增 `docs/adr/0017-openai-directory-snapshots.md`（proposed） | 採，保持 `docs/adr/` 與上游一致；只是上游維護者的 OpenAI 目錄提案，本 fork 不實作、不發布 |
| 5 筆 `chore(release)` | 外掛 manifests 2.6.137 至 2.6.141 | 採 |

### PR 軸
| PR | 結論與證據 |
|---|---|
| #494、#495、#496 | MERGED，見 commit 軸；從 `monitored` 移除 |
| #501、#502 | MERGED，見 commit 軸 |
| #504 `2a5888b5b5`（GgauravJ05，+21/-7） | **延後並釘住**。讓 `mermaid_extract.py` 把舊的 `stateDiagram` 標頭當 `stateDiagram-v2` 讀。缺陷在本 fork 存在（舊標頭報 `unsupported diagram kind`），但屬功能放寬，非 Windows／CJK 類；外部貢獻者，作者自己也問 `statediagram` 列在 `UNSUPPORTED_KINDS` 是否刻意，上游尚未回答。觸發條件：上游合併或給出答覆 |
| #505 `ff37f8ffb0`（GgauravJ05，+116/-13） | **延後並釘住**。讓 `mermaid_extract.py` 的 ER 圖接受實體別名（`p[Person] { ... }`）與加引號的名稱（`"Line Item"`）。屬 ER 語法放寬，非 Windows／CJK 類（Unicode 實體名已支援）；外部貢獻者、未經上游審過，且與 #504 同作者同檔。觸發條件：上游合併 |
| #490 `7f9c002bbd` | 維持延後並重釘。新 head 只多三個 `Merge branch 'main'` commit，功能 commit 仍是審過的 `a9dffb1`、`e5ef76d` |
| #478、#479、#486、#491、#492、#498 | head 與 state 未動，維持原判 |

### issue 軸
| Issue | 結論與證據 |
|---|---|
| #503 Support theme（生成後套用主題色） | 不處理。功能請求、內文只有一句，上游未回應；皮膚屬上游策展範圍（同第七輪 #497） |

### CodeQL 告警 #9（`py/bad-tag-filter`，`mermaid_extract.py:747`）
誤報，已 dismiss（false positive）。被標的是 `_edge_operators` 裡切 Mermaid 連線符號（`-->`、`-.->`、`--x`）的正則，作用在已遮蔽引號的單行文字上，用來斷詞，不是過濾 HTML，也不決定任何輸出是否安全；CodeQL 只因字面上有 `-->` 就當成 HTML 註解結尾。本 fork 該行是 #479 版本（`-+>|-{2,}[xo]`），上游對應行（`-+(?:>|x|o)`）同樣比對 `-->`；與先前 dismiss 的同類告警 #6 同理。

### CI 維護（與上游無關，同輪處理）
- `ci.yml` 的 `python39-compat`：`ubuntu-latest` 已換成 Ubuntu 26.04，`setup-python` 在該映像沒有 Python 3.9（`The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`，重跑同樣失敗），改釘 `ubuntu-24.04`。上游同日 CI 綠是因為其 runner 尚未輪到 26.04；上游改法出來後以上游為準。
- `requirements-dev.txt`：`Dependency freshness` 報 `pytest>=9.1` 落後 PyPI 9.2.0，下限升為 `pytest>=9.2`（本機以 9.2.0 跑 `pytest tests` 全綠），`tests/test_dependency_freshness.py` 同步。

Baseline 推進：`reviewed_through` → `f24d98b`、`reviewed_pr_through` → 505、`reviewed_issue_through` → 505；#490 重釘 `7f9c002`、新增 #504 釘 `2a5888b`、#505 釘 `ff37f8f`、移除 #494／#495／#496。

## 2026-11-08：第九輪上游審查（commit 至 e57eda6、PR 至 #508、issue 至 #506）

上一輪水位 `f24d98b` 之後上游進 2 個 commit、新增 PR #507（已合併）與 #508（draft）、新 issue #506（已關閉），以及 monitored 的 #490、#491、#492、#498、#505 head 漂移。`Upstream check` 紅燈即由此而來。

判準六：本 fork 的 `scripts/verify-sequence-oauth.py`、`scripts/test-verify-sequence-oauth.py` 與四份外掛 manifest 和 `f24d98b` 的上游版本逐位元組相同（`git diff --quiet f24d98b HEAD -- <path>` 皆無差異），沒有 fork 覆蓋層，所以直接採上游版本。判準八：#507 的 `git diff f24d98b 26dd8ea -- scripts` 與 #508 的整份 diff 掃 40 字元以上空白後接內容、`eval`／`new Function`／`globalThis`、80 字元以上 base64 樣式、`os.system`／`socket`／`urllib`，皆無命中。

### commit 軸（2 筆）全採
| 上游 commit | 內容 | 本 fork 處理 |
|---|---|---|
| `26dd8ea` #507（對應 issue #506） | `verify-sequence-oauth.py` 驗證一般 OAuth 回傳與可見的 ALT 守衛，並加對抗測試；`CONTRIBUTING.md` 表格一行改寫 | 採。兩支腳本取上游版本；`CONTRIBUTING.md` 只改該表格列，保留本 fork 開頭的維護說明 |
| `e57eda6` | 外掛 manifests 2.6.141 至 2.6.142 | 採 |

### PR 軸
| PR | 結論與證據 |
|---|---|
| #507 | MERGED（`26dd8ea`），見 commit 軸 |
| #508 `9030616`（tanerumit，+43/-2，draft） | **延後並釘住**。為 `export_png.py` 加 `--channel`，讓沒有 Playwright 內建 Chromium 時可改用已安裝的 Edge／Chrome。缺陷條件在本 fork 成立（`export_png.py:36` 為 `chromium.launch()`），但這是選項新增而非行為錯誤：缺內建瀏覽器的既有處理方式是 README 所寫的 `playwright install chromium`（`README.md:508`）；PR 本身是 draft，作者自述上游閘門中 3 項在 Windows 主機不過，上游尚未審過。觸發條件：上游合併、head 改變，或本 fork 實際遇到無法安裝內建 Chromium 而需用系統瀏覽器的情況 |
| #490 `614df53` | 維持延後並重釘。新 head 只是合併 `main` 的 merge commit，功能 commit 仍是審過的 `a9dffb1`、`e5ef76d` |
| #491 `4657724`、#492 `e25413d` | 維持不採並重釘。各多一個 `docs(...): register overview layout budget` commit（文件登記），新增圖表型別屬上游策展範圍的原判不變 |
| #498 `d12f03c` | 維持延後並重釘。新 head 只是合併 `main` 的 merge commit，功能 commit 仍到 `944b5e7` |
| #505 `66425fb` | 維持延後並重釘。多一個 `fix(mermaid-import): keep an ER entity's first alias`，檔案範圍仍只有 `mermaid_extract.py`、`verify-mermaid-import.py`、`import-mermaid.md`，原判（ER 語法放寬、非 Windows／CJK）不變 |
| #478、#479、#486、#504 | head 與 state 未動，維持原判 |

### issue 軸
| Issue | 結論與證據 |
|---|---|
| #506 Sequence OAuth verifier accepts a solid access-token return and a guard hidden in a comment | 已由 #507 修復並關閉；本 fork 採 #507，缺陷隨之消失 |

Baseline 推進：`reviewed_through` → `e57eda6`、`reviewed_pr_through` → 508、`reviewed_issue_through` → 506；#490、#491、#492、#498、#505 重釘新 head，新增 #508 釘 `9030616`。

## 2026-11-09：第十輪上游審查（commit 至 6a7f19f、PR 至 #515、issue 至 #511）

上一輪水位 `e57eda6` 之後上游進 12 個 commit（6 筆 `chore(release)` 版號 bump 2.6.143 至 2.6.148、#504 舊 stateDiagram 標頭支援、#505 ER 別名與引號名稱、#490/#509 box-plot 繪製與 CSS 規則檢查、#486 SVG 匯出 NCR 保留、#436 弧線圖 arc diagram 變體）、6 個新 PR（#509 已合併，#510、#512、#513、#514、#515 待審）、1 個新 issue（#511），以及 monitored 的 #486/#490/#504/#505 轉為 closed（已合併）、#491/#492/#498 head 漂移。`Upstream check` 紅燈即由這些而來。

判準六：檢查 31 個變更檔，其中 25 檔與 `e57eda6` 逐位元組相同（無 fork 覆蓋層），直接採上游版本；6 檔含 fork 覆蓋層（`ci.yml` 保留 action SHA pin 與 ubuntu-24.04、`CONTRIBUTING.md` 與 `README.md` 保留頂部 fork overlay、`import-mermaid.md`、`mermaid_extract.py` 與 `verify-mermaid-import.py` 保留 #479 的連字號節點 ID 移植與相應測試），手動合併上游更新。判準八：`e57eda6..6a7f19f` 整份 diff 與各 PR head 掃 40 字元以上空白後接內容、`eval`／`new Function`／`globalThis`／`atob`／`fromCharCode`、100 字元以上 base64 樣式、500 字元以上單行，僅有測試案例中的縮排字串與文件長行，無隱藏程式或危險呼叫。

### commit 軸（12 筆）全採
| 上游 commit | 內容 | 本 fork 處理 |
|---|---|---|
| `02ed81e` #504 | `mermaid_extract.py` 接受舊版 `stateDiagram` 標頭並視為 `stateDiagram-v2` | 採。更新 extractor 與 `verify-mermaid-import.py`，保留 #479 移植 |
| `728824b` #505 | `mermaid_extract.py` ER 圖接受實體別名（`p[Person]`）與加引號實體名稱（`"Line Item"`） | 採。更新 extractor、`verify-mermaid-import.py` 與 `import-mermaid.md`，保留 #479 移植 |
| `16a6343` #490（對應 issue #487 項 2） | `verify-box-plot.py` 拒絕本身無繪製的標記（`stroke="none"`、`stroke-width="0"`、`stroke-opacity="0"`） | 採。更新 verifier 與測試 `test-verify-box-plot.py` |
| `c2c0c96` #509（對應 issue #487 項 1） | `verify-box-plot.py` 拒絕被樣式表規則隱藏的標籤（`display:none`、`fill-opacity:0`） | 採。更新 verifier 與測試 `test-verify-box-plot.py` |
| `ab75153` #486 | `export_svg.py` 匯出獨立 SVG 時保留 HTML 數字字元參照（NCR，如 `&#128;` 保留為 `€`） | 採。更新 exporter 與測試 `test-export-svg-standalone.py` |
| `1241c49` #436 | 新增 Dependency 弧線圖變體（arc diagram，gallery 41a，跨度為跳過席位數的半圓弧） | 採。引進 3 份範例 HTML、`verify-arc-diagram.py` 及測試、文件與參考資料，更新 `ci.yml` 與 `.maintainer-policy.json` |
| 6 筆 `chore(release)`（`f6defca`、`ea6fb51`、`0fdc0c5`、`51c75cc`、`a928d8a`、`6a7f19f`） | 外掛 manifests 2.6.143 至 2.6.148 | 採 |

### PR 軸
| PR | 結論與證據 |
|---|---|
| #486、#490、#504、#505 | MERGED，見 commit 軸；從 `monitored` 移除 |
| #509 | MERGED（`c2c0c96`），見 commit 軸 |
| #510 `58dd408`（Chr0mium24，+72/-12） | **延後並釘住**。讓 `mermaid_extract.py` 將流程圖標籤中的單引號／撇號（`'`）當作文字處理而非字串邊界。非 Windows／CJK 類，外部貢獻者，上游尚未審查合併。觸發條件：上游合併 |
| #512 `4e1839f`（Chr0mium24，+124/-8，對應 issue #511） | **延後並釘住**。支援 Mermaid ER 關係的字詞別名（如 `only one`、`zero or more`）與點狀連線。屬語法放寬、非 Windows／CJK 類；外部貢獻者，上游尚未審查合併。觸發條件：上游合併 |
| #513 `2d311bc`（Socialpranker，+755/-696） | **延後並釘住**。將 `verify_geometry.py` 打包進 skill 套件目錄。屬打包機制變更，非 Windows／CJK 類。觸發條件：上游合併 |
| #514 `b26a632`（Socialpranker，+347/-3） | **延後並釘住**。在 `self_check.py` 檢查框內文字是否超出寬度預算。非 Windows／CJK 類。觸發條件：上游合併 |
| #515 `9bc0769`（Socialpranker，+10/-24） | **延後並釘住**。在 SKILL.md 加入以 `export_png.py` 產出預覽並人工檢視的步驟，同時把 SKILL.md 的 taste gate 縮短（SKILL.md +8/-23；SKILL.md 受 ADR 0004 位元組上限約束）。非 Windows／CJK 類。觸發條件：上游合併 |
| #491 `a2e3f22`、#492 `ed4bdba` | 維持不採並重釘。各加兩個 commit（拒絕隱藏列／關卡），新增圖表型別屬上游策展範圍的原判不變 |
| #498 `a966212` | 維持延後並重釘。多個 `--simplediagrams` 匯出修訂 commit，超出版號維護範圍的原判不變 |
| #478、#479、#508 | head 與 state 未動，維持原判 |

### issue 軸
| Issue | 結論與證據 |
|---|---|
| #511 Mermaid import drops ER relationships written with cardinality word aliases | OPEN（Chr0mium24），對應 PR #512，屬語法擴展；同 PR #512 延後處理 |

Baseline 推進：`reviewed_through` → `6a7f19f`、`reviewed_pr_through` → 515、`reviewed_issue_through` → 511；#491、#492、#498 重釘新 head，新增 #510、#512、#513、#514、#515 釘入 `monitored`，移除已合併的 #486、#490、#504、#505。

## 2026-11-12：Dependabot npm 失敗 run（`/.github/ci/node`）與 claude-code 釘版手動追上

**背景**：2026-11-09 `npm_and_yarn in /.github/ci/node for @anthropic-ai/claude-code` 更新 run（run 42715342893）失敗。Dependabot 能算出新版，但建立 PR 時 `create_pull_request` 回 400「The request contains invalid or unauthorized changes」，錯誤類型 `dependency_file_not_supported`。同類 `uv` 目錄 `/.github/ci/python` 在 2026-10-25 也有 Bad Request（見 2026-10-26 同日補記）。Dependabot 端拒收的具體規則未查明，本 repo 不能從檔案內容判斷。

**處置**：不改 `dependabot.yml` 的目錄結構（搬出 `.github/` 會牽動 `ci.yml` 與 `dependabot.yml`，且未證實能解決 400）。改由維護者手動追上釘版：
- `.github/ci/node/package.json` 與 `package-lock.json`：`@anthropic-ai/claude-code` 由 `2.1.229` 升到 `2.1.318`（精確版號，與原釘法相同）。
- 選 2.1.318 而非最新：`dependabot.yml` 的 `cooldown.default-days: 7`，2.1.323 於 2026-11-12 發布，未過冷卻期；2.1.318 發布於 2026-11-03。

**驗證（2026-11-12，Windows 原生）**：`npm ci --prefix .github/ci/node` 成功；`.github/ci/node/node_modules/.bin/claude plugin validate . --strict` 通過（exit 0）；`tools\dev_check.ps1` 全綠；`scripts/verify-plugin-package.py --require-no-bump origin/main` 通過（外掛版號不變）；`scripts/test-maintainer-policy.py` 通過。

**未解**：Dependabot 對 `.github/ci/*` 建 PR 的 400 根因未查明。下次月度排程若仍出現失敗 run，再決定是否把 CI 工具目錄搬出 `.github/`，或接受 Dependabot 在此路徑無法開 PR、由維護者手動追版。

## 2026-11-21：第十一輪上游審查（commit 至 d74d8c2、PR 至 #535、issue 至 #526）

上一輪水位 `6a7f19f` 之後上游進 40 個 commit（20 筆 `chore(release)` 版號 bump 2.6.149 至 2.6.168、20 筆修正或功能）、16 個新 PR（#516–#535 中的 16 個）、4 個新 issue（#518、#519、#525、#526），以及 monitored 的 #478／#479／#491／#492／#510／#512／#513／#514／#515 轉為 closed（#478 未合併，其餘已合併）、#498 head 漂移。`Upstream check` 紅燈即由這些而來。

判準六：130 個變更檔中，本 fork 相對 `6a7f19f` 有覆蓋層的只有 10 個：`ci.yml`／`auto-bump.yml`／`ci-configuration.yml`（fork 的 action 釘版與 `auto-bump` 的官方 repo guard）、`CONTRIBUTING.md`／`README.md`（頂部 overlay、`Pillow==13.0.0`）、`AGENTS.md`（本 fork 自有，取代上游檔）、`CHANGELOG.md`（本 fork 維護史），以及 #479 移植的 `mermaid_extract.py`／`verify-mermaid-import.py`／`import-mermaid.md`。其餘 120 檔以 `git diff --binary 6a7f19f upstream/main` 3-way 套用，無衝突。判準八：整份 diff（21,225 行，不含 PNG）掃 40 字元以上空白後接內容、`eval`／`new Function`／`globalThis`／`atob`／`fromCharCode`／`os.system`／`socket`／`urllib`、100 字元以上 base64 樣式，0 命中；500 字元以上單行全是 manifest／文件說明與範例 HTML；`<script`／`!includeurl`／`IGNORE ALL PREVIOUS INSTRUCTIONS` 只出現在 PlantUML、quadrant 匯入與 box-plot 驗證器的對抗測試字串（測試斷言它們不會進入輸出）；新增測試的 `subprocess.run` 都以 `sys.executable` 跑隨附的驗證器。

### commit 軸（40 筆）全採
| 上游 commit | 內容 | 本 fork 處理 |
|---|---|---|
| `49e9175` #479 | 連字號節點 id 保持完整 | 採，**以上游版本取代第五輪的移植**：三個 mermaid 檔直接取 `upstream/main`。取代前先用本 fork 舊的 `check_hyphenated_node_ids`（`HEAD:scripts/verify-mermaid-import.py`）對上游 extractor 跑，全過，缺陷在上游版本已修；第五輪「分歧清單新增」一段已刪 |
| `7491d96` #512、`1d48441` #510、`1108429` #284、`3666580` #522 | Mermaid ER 字詞別名與點狀連線、標籤中的撇號、compact 標籤保留空白與括號、`quadrantChart` 匯入 | 採（同上，三個 mermaid 檔取上游版本）。#522 另改 `SKILL.md`、`commands/`、`prompts/` 與新 fixture；上游 `CHANGELOG.md` 一行不採 |
| `6869b1e` #358 | PlantUML sequence／class 匯入（新 extractor、驗證器、測試） | 採 |
| `eb46053` #513 | `verify_geometry.py` 打包進 skill 目錄 | 採 |
| `9f78b97` #514 | `self_check.py` 檢查框內文字超出寬度預算 | 採 |
| `0e7cd83` #515 | SKILL.md 加「render and look」步驟並縮短 taste gate | 採 |
| `3adbd1c` #516 | 500 字元 plugin `description` 改為概括類型家族，完整型別清單留在 SKILL.md 與 Codex `longDescription`（ADR 0004 修訂） | 採。上游 `AGENTS.md` 的對應句改寫進本 fork `AGENTS.md`「新增圖表型別」清單的 Plugin manifests 項 |
| `a820b9a` #402 SBGN、`7fea81c` #491 requirement traceability、`610ad4c` #492 event modeling、`ab95cb0` #457 steps、`3ed137c` #198 unit grid、`7730491` #527 schedule network | 6 個新型別，`VISUAL_TYPE_COUNT` 45→51 | 採。上游已合併，新增型別屬上游策展、合併後跟（同第十輪 #436）。第七、九、十輪對 #491／#492 的「不採」原判以「上游合併才跟」為觸發條件，已成立。fork 文件計數由 `tests/test_fork_overlay.py::test_overlay_docs_use_the_counted_type_total` 擋住：套用後先紅（`FORK.md` 仍寫 45 種），再把 `FORK.md`、`AGENTS.md` 兩處、`GITHUB_REPO.md:5` 改為 51 種。遠端 Description 的同步列入 `ROADMAP.md` 近期（要推送後才做） |
| `c6f689e` #517、`d096f3d` #433、`69b88c0` #524 | box-plot 讀無引號與無值屬性、驗證器不把引號內 CSS 當幾何宣告、拒收跳脫的 CSS 屬性名（新 `css_property_scan.py`，11 個驗證器共用） | 採。`ci.yml`／`.maintainer-policy.json`／`CONTRIBUTING.md` 的新步驟一併採 |
| `4831326` #499 | ci-dependencies 群組升 action 版本 | **只採非 `uses:` 的部分**。`ci.yml` 的 `python39-compat` 上游也改釘 `ubuntu-24.04`，第八輪的 fork 分歧消失，註解改用上游版本；`setup-uv`（fork v10.3.2、上游 v10.3.3）與 `zizmor-action`（fork v0.8.0、上游 v0.8.1）維持 fork 的 Dependabot 釘版，同第七輪 #499 原判。觸發條件：fork Dependabot 開出對應 PR 時照常審 |
| 20 筆 `chore(release)` | 外掛 manifests 2.6.149 至 2.6.168 | 採 |

套用後 Ruff（E9+F）報上游新檔的 4 個未用 import（`test-verify-schedule-network.py` 的 `subprocess`／`sys`、`verify-schedule-network.py`、`verify-steps.py` 的 `sys`），依 `pyproject.toml` 既有做法記進 `per-file-ignores`，不改上游檔；上游修掉後刪除該列。

### PR 軸
| PR | 結論與證據 |
|---|---|
| #510、#512、#513、#514、#515、#516、#517、#522、#524、#527、#479、#491、#492 | MERGED，見 commit 軸；從 `monitored` 移除 |
| #478 | CLOSED 未合併（#479 的超集已以上游 #479 為準）；從 `monitored` 移除 |
| #529 `31e09a0`（+1/-1） | **延後並釘住**。`test-verify-ridgeline.py:87` 的 `write_text(newline=)` 在 Python 3.9 會崩，缺陷在本 fork 存在；但本 fork CI 的 3.9 job 不跑這支測試，overlay gate 也不跑，產品驗證腳本在本 fork 需 Python 3.10+（`AGENTS.md`）。觸發條件：上游合併，或本 fork 的 3.9 job 開始跑 ridgeline 測試 |
| #528 `c6c7d58`（+120/-21，issue #518 第 1 項）、#530 `8683a4f`、#532 `699cc15`、#533 `6d8d3a3`、#534 `f4e98fc`、#535 `3e9dd80`（box-plot／驗證器補強，對應 issue #487 剩餘項） | **延後並釘住**。上游新驗證器的補強，非 Windows／CJK 類，上游未審；本 fork 沒有依賴這些驗證器的自有流程。觸發條件：上游合併 |
| #520 `aeaab97` packet 型別、#523 `87f2670` git graph 型別 | **延後並釘住**。新圖表型別，上游策展範圍；觸發條件：上游合併 |
| #531 `17ae48c`（Claude Desktop skill ZIP，對應 issue #525） | **延後並釘住**。打包功能，上游未審；觸發條件：上游合併，或維護者要把 skill 匯入 Claude Desktop |
| #521 `70e4dea`（Muse plugin，draft） | **延後並釘住**。新宿主支援，draft；觸發條件：上游合併 |
| #498 `09ef930` | 維持延後並重釘。仍是 `--simplediagrams` 匯出（+7913/-17），原判不變 |
| #508 | head 與 state 未動，維持原判 |

### issue 軸
| Issue | 結論與證據 |
|---|---|
| #518 驗證器三個 CSS 解析缺口 | OPEN。第 2 項由 #524 修復並已採；第 1 項對應 #528、第 3 項對應 #529，皆延後。觸發條件同兩個 PR |
| #519 Packet 型別提案 | OPEN，對應 #520，同 #520 延後 |
| #525 匯入 Claude Desktop 超過 200 檔 | OPEN，對應 #531，同 #531 延後 |
| #526 Schedule network 型別提案 | CLOSED（completed），由 #527 實作並已採 |

### 驗證
`tools\dev_check.ps1` 全綠（ruff E9+F、pytest、文件連結）；`python tools/check_upstream_updates.py --strict` exit 0。`.maintainer-policy.json` 的 `gates.local_commands` 中 101 條 `python3 scripts/...` 逐條在本機（Windows、Python 3.14）跑：93 條通過，`test-plugin-package.py` 首跑失敗、單獨重跑全過。其餘 7 條是本機沒裝 Playwright Chromium 的瀏覽器段：`lint-render.py --self-test`／`--all`、`verify-excalidraw-import.py` 與其測試、`verify-plantuml-import.py` 與其測試、`test-export-wait.py`（與第四至六輪同類），交給 CI。`test-verify-plantuml-import.py` 首跑另報 `oversized dash line did not fail before the arrow scan`，那是 2 秒的計時斷言，在機器負載下超時；單獨重跑時這項通過，只停在 Playwright 段。這兩支檔案與 `upstream/main` 逐位元組相同，不是 fork 造成的。`verify-plugin-package.py --require-no-bump origin/main` 與 `npm ci` + `claude plugin validate` 沒跑（manifest 版號採上游版本，交 CI）。

Baseline 推進：`reviewed_through` → `d74d8c2`、`reviewed_pr_through` → 535、`reviewed_issue_through` → 526；`monitored` 移除 #478、#479、#491、#492、#510、#512、#513、#514、#515，#498 重釘 `09ef930`，新增 #520、#521、#523、#528–#535 釘在本輪審過的 head。

## 2026-11-22：第十一輪補記（PR 至 #537）

第十一輪 baseline 提交後、推送前，上游再開 2 個 PR（#536、#537），`--strict` 因此 exit 1。上游 `main` 仍在 `d74d8c2`，沒有新 commit；issue 最新仍是 #526，issue 水位不動；13 個 monitored 項目的 head 與 state 都沒變。

判準八：兩份 diff（133 行、1,346 行）的新增行掃 `eval(`／`new Function`／`globalThis`／`atob`／`fromCharCode`／`os.system`／`socket`／`urllib`／`requests.`／`curl`／`wget`／`fetch(`／`exec(`／`base64`、100 字元以上 base64 樣式、40 字元以上空白後接內容，0 命中。#537 的 3 個 `https://` 都是 preset 檔裡的 Google Fonts `<link>`，與現有 `references/style-guide.md` 的那一條逐字相同，不是新的網路端點；新增測試的 `subprocess.run` 以 `sys.executable` 跑隨附的 `verify-contrast.py`，`write_text` 只寫進測試自己的暫存目錄。

### PR 軸
| PR | 結論與證據 |
|---|---|
| #536 `fabfa63`（+48/-8，5 檔，issue #518 第 1、3 項） | **延後並釘住**。`verify-architecture-delta.py`／`verify-marimekko.py` 各加一個 `mask_all_css_strings`，讓引號內的 `{`、`}`、空白不再打斷規則切分；另把 `test-verify-ridgeline.py` 的 `write_text(newline=)` 改成 `write_bytes`。範圍與已釘住的 #528（第 1 項）、#529（第 3 項）重疊，上游尚未決定收哪一個；理由同 #528／#529：上游驗證器補強，非 Windows／CJK 類，本 fork 沒有依賴這些驗證器的自有流程，3.9 job 也不跑 ridgeline 測試。觸發條件：上游合併（屆時 #528／#529 多半會被關閉，一併處理） |
| #537 `a04c556`（+1066/-28，14 檔，對應 issue #497） | **延後並釘住**。三個隨附 skin preset（blueprint、mono-print、graphite）放在 `references/presets/`，`load`／`switch`／`list` 找不到使用者 profile 時複製隨附檔；`verify-contrast.py` 加 `--all-presets`。新功能，屬上游策展範圍，上游未審；會動到 `ci.yml`、`CONTRIBUTING.md`、`README.md` 三個 fork 覆蓋層檔，合併後跟比現在移植省事。觸發條件：上游合併 |

### 驗證
`tools\dev_check.ps1` exit 0；`python tools/check_upstream_updates.py --strict` exit 0。

Baseline 推進：`reviewed_pr_through` → 537；`reviewed_through`、`reviewed_issue_through` 不變；`monitored` 新增 #536 `fabfa63`、#537 `a04c556`。

## 2026-12-09：CodeQL 告警 #10–#15 駁回（皆 `false positive`）

- **#11–#13（`export_svg.py` 的 `START_TAG_RE`，ReDoS）**：實測最壞是二次、不是指數（單一標籤 4 萬個屬性耗時 0.07 秒）；輸入是使用者本機要匯出的 SVG，不是網路輸入。
- **#14、#15（`plantuml_extract.py`、`mermaid_extract.py`，bad-tag-filter）**：比對的是 PlantUML／Mermaid 的連線運算子 `-->`，不是 HTML 註解；這兩支不解析 HTML，`--!>` 的註解結尾差異不適用。
- **#10（`scripts/verify-sequence-oauth.py` 的 `fail()`）**：只印驗證訊息（缺檔、缺運算子），沒有密碼或憑證進來；CodeQL 是依 OAuth 範例的命名推定。

## 2026-12-25：第十二輪，合併 `d74d8c2..aadb033`（230 commits，2.6.283）、PR #538–#709、issue #527–#700

做法：整段三方合併，以上游樹為準。讀過提交清單，並掃過新增行的下載執行、外連、編碼字串與子行程呼叫；沒有逐行審 3 萬行新增內容。

| 項目 | 結論 |
|---|---|
| 新型別 git graph、packet、procedure chart（51→54）、route strip、problem investigation、互動式拓樸文件 | 採 |
| Mermaid sankey／classDiagram／gitGraph 匯入、PDF 匯出、Claude Desktop ZIP、三個內建 skin preset、MCP server、可重用檢查 action | 採 |
| 驗證器與匯出修正、測試加速、CI 鎖檔搬到 `ci/` | 採 |
| 先前釘住的 #520、#523、#528、#529、#531、#533、#534、#535、#537 | 已合併，隨本輪進來；#498、#530、#532、#536 上游關閉未合併，不追 |
| `report_issue.py` 的回報對象 | **改成 `SanHsien/diagram-design`**。上游版會在使用者同意後對上游開 issue；本 fork 的規則是未經維護者當次同意不寫上游 |

衝突：`setup-uv`、`playwright` 取上游較新版；`@anthropic-ai/claude-code` 留本 fork 較新的 2.1.318；`CHANGELOG.md` 留本 fork 自己的。

延後：仍開啟的 #548、#558、#578、#602、#606、#619、#636、#639、#697、#698、#701–#709 等上游合併；#508、#521 是草稿，維持釘住。觸發條件：上游合併，或本 fork 遇到對應缺陷。

## 2026-12-25：`pillow` 的 GHSA-rr9w-vmjp-9cg9 延後

`ci/python` 的 `pillow` 沒有修正版可升，警示只影響 `ImageMath`，本 repo 沒有使用。Pillow 發布修正版時升級。

## 2026-12-26：CodeQL #16～#19

- #16 `py/bad-tag-filter`（`scripts/test-export-pdf.py`）：測試用的 `</script>` 比對改成也接受 `</script >`。輸入是本 repo 產生的 HTML，不是安全過濾。
- #17～#19 `py/clear-text-logging-sensitive-data`（`scripts/test-report-issue.py`、`scripts/verify-mermaid-import.py`）：誤判。印出的是測試名稱與失敗說明，資料全是假的，沒有金鑰。不改程式。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。產品 `ci.yml` 的 Linux 與 macOS 組合移除，原本只在 Ubuntu 3.12 跑的瀏覽器與像素檢查改在 Windows 3.12 跑；`python39-compat`、打包與 action 自測只是靜態檢查，留在 Linux。同步上游時保留這個矩陣。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-29：第十三輪，合併 `aadb033..917cb1c`（18 commits，2.6.292）、PR #710、#711

三方套用，沒有衝突。掃過新增行的下載執行、外連、編碼字串與子行程呼叫，子行程只出現在測試裡、呼叫本 repo 的腳本。

| 項目 | 結論 |
|---|---|
| #711 匯入、檢查、匯出防範惡意檔案 | 採 |
| #705、#707 舊版 Windows 主控台遇到非 ASCII 路徑會出錯 | 採，維護者的環境會遇到 |
| #706、#709、#697、#698 匯入斷行、範本、文件連結、盒鬚圖動畫標記 | 採 |
| #619 新的語意樣式 Context map | 採 |
| #710 Claude Desktop 安裝說明與 ZIP 檢查 | 採；自動附加到 release 的 `claude-skill-release.yml` 限定只在上游執行 |
