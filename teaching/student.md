# Git / GitHub
## 從本機提交到第一個 PR

**目標**：做一筆能說清楚原因的提交，推送工作分支，再到 GitHub 開 PR、讀懂改動。

**案例**：小組有人說報告「好了」。如果今天要交，你會先確認誰檢查過什麼？這次用三行文字訂出 `todo`、`doing`、`done` 的條件。

:::info
本次為 30 分鐘實作。0–11 分鐘先看講師完整示範。11–27 分鐘換你在實作庫跟做。最後 3 分鐘出示結果、回答離場題。所有指令在 Windows PowerShell 7 執行。
:::

---

## 課前準備

安裝 Git 和 GitHub CLI（`gh`），登入 GitHub。先建立自己的私有儲存庫，clone 到電腦，再把提案的起始檔提交並推上 `main`。講師使用另一個庫示範，你在實作庫完成同一個流程。

[課前建庫、clone 與基準指令](https://github.com/robylin829/git-team-practice/blob/main/teaching/prepare.md) · [專案任務](https://github.com/robylin829/git-team-practice/blob/main/PROJECT.md)

在練習資料夾執行：

```powershell
gh auth status
git status --short --branch
git remote -v
git branch --all
Get-Content -LiteralPath task-status.txt
Test-Path -LiteralPath status-guide.txt
```

- [ ] 目前在 `main`，工作目錄乾淨，`origin` 是實作庫。
- [ ] 本機與遠端分支清單尚未出現 `feat/task-status`。
- [ ] 狀態為 `todo`，最後一行顯示 `False`。說明檔將在這次練習建立。

如果之前已完成這個練習，請用新的副本與新的私有庫。若共用講師電腦，接手時先核對終端機的 `origin` 是預備好的實作庫。

---

## 先看示範：改動目前在哪裡？（0–11 分）

Git 記錄電腦上的版本。GitHub 上的遠端儲存庫讓其他人可以讀取已推送的分支、比較差異和討論提案。

講師操作時，先預測一件事：**本機做完 commit，重新整理 GitHub，分支選單會看到什麼？** 等講師推送後，再用同一筆提交的短 SHA 查證。SHA 是 Git 給提交的識別碼，畫面通常只顯示它的前幾碼。

| 位置 | 放什麼 | 怎麼確認 |
| --- | --- | --- |
| 工作目錄 | 目前存到檔案裡的文字 | `Get-Content status-guide.txt` |
| 暫存區 | 這次選進下一筆提交的內容 | `git diff --staged` |
| 本機提交 | 已記住的版本與修改原因 | `git log -1 --oneline` |
| GitHub 工作分支 | 已推送到遠端的版本 | 分支選單、檔案和提交紀錄 |

```mermaid
flowchart LR
    A["寫進度說明"] -->|"add"| B["暫存區"]
    B -->|"commit"| C["本機提交"]
    C -->|"push"| D["GitHub 工作分支"]
    D -->|"開 PR"| E["比較工作分支與 main"]
```

---

## 實作：從一個文字檔到一個 PR（11–27 分）

### Step 1／4｜開工作分支，定義完成條件（11–14 分）

`main` 保留原版，工作分支記錄你要提出的修改。先切到新分支：

```powershell
git switch -c feat/task-status
git branch --show-current
```

把下面整個區塊一起貼上。你可以先把 `done` 的例句換成一件能實際查驗的事。

```powershell
@'
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：已核對簡報中的圖片來源。
'@ | Set-Content -LiteralPath status-guide.txt -Encoding utf8
Get-Content -LiteralPath status-guide.txt
git status --short
```

- [ ] 目前分支是 `feat/task-status`。
- [ ] 讀出 `done` 的條件。看到 `?? status-guide.txt`，表示 Git 找到了尚未追蹤的新檔。

---

### Step 2／4｜先看差異，再做一筆提交（14–18 分）

```powershell
git add -- status-guide.txt
git --no-pager diff --staged
```

以 `+` 開頭的文字是新增行。找到 `+done`，再確認差異只有這份說明檔。這一筆只處理同一件事：讓組員用一致的條件判斷進度。

:::warning
`git add` 選入的是執行當下的檔案內容。若你之後又改了文字，重新執行 `git add` 和 `git diff --staged`，確認下一筆提交會收進新版。
:::

```powershell
git commit -m '定義三種進度，讓組員能判斷報告是否完成'
git log -1 --oneline
```

- [ ] 記下提交訊息左側的短 SHA。
- [ ] 刷新 GitHub 儲存庫頁面，打開分支選單。此時預期還找不到 `feat/task-status`。

---

### Step 3／4｜推送，確認 GitHub 上是同一筆（18–22 分）

```powershell
git push -u origin feat/task-status
gh repo view --web
```

在 GitHub 切到 `feat/task-status`，開啟 `status-guide.txt`，核對提交紀錄的短 SHA。再切回 `main` 比較檔案清單。

- [ ] 工作分支有新檔，提交編號和本機相同。
- [ ] `main` 保留原本的檔案清單。說出哪一步把改動送到了 GitHub。

---

### Step 4／4｜開 PR，自己讀差異（22–27 分）

PR（Pull Request，合併請求）把分支上的修改變成可討論的提案。這次由 `feat/task-status` 提供改動（head），向 `main` 提出合併（base）。

```powershell
gh pr create --base main --head feat/task-status --title '請確認小組的進度定義' --body '補上 todo、doing、done 三種進度。請在 Files changed 檢查完成條件。'
gh pr view feat/task-status --web
```

- [ ] 找到 Open PR，確認畫面顯示 `feat/task-status` 要合入 `main`。
- [ ] 打開 **Files changed**，指給講師看新增的 `done`，用自己的話說出需要檢查什麼。

---

## 離場題（27–30 分）

:::success
出示你的 Open PR、提交短 SHA，以及 Files changed 裡的新增行。保留這個 PR，後續練習可以用同一個提案繼續。
:::

想像隔天你把 `done` 改得更清楚，也在同一條分支做了第二筆 commit。打開原 PR，畫面仍是舊句子。**下一步你會輸入什麼指令？做完到哪裡查證？**

---

## 排錯

| 現象 | 先做什麼 |
| --- | --- |
| 分支已存在 | 先用 `git branch --all` 和 `git status` 查進度。如果要從頭練習，換新的實作庫。 |
| GitHub 找不到新檔 | 用 `git remote -v` 核對儲存庫，確認已 push 並切到工作分支。 |
| 推送顯示權限錯誤 | 用 `gh auth status` 和 `git remote -v` 核對登入帳號與目標庫。 |
| 已開過 PR | 執行 `gh pr view feat/task-status --web` 回到原提案。 |

## 延伸練習

保留 Open PR，接著做學生操作手冊第 4–6 關，練習 `restore` 和 `revert`。完成第 7 關的檢查並建立 `PR-DRAFT.md` 後，更新原本的 PR 說明：

```powershell
gh pr edit feat/task-status --body-file PR-DRAFT.md
gh pr view feat/task-status --web
```

正式課程若有組員，可以沿用同一個 PR 練習審查、合併和同步。[雙人協作手冊](https://github.com/robylin829/git-team-practice/blob/main/docs/02-雙人協作.md)

[原 HackMD 教材](https://hackmd.io/UNOduc7MTTiZYFzy9pgdsw)
