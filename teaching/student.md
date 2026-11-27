# 小組報告的進度怎麼寫？用 Git 和 GitHub 提出第一個修改

## Today's Issue

同學甲在報告進度欄寫「好了」，乙讀成「內容已校對」，甲其實只想說「初稿寫好了」。你想訂出三個全組都看得懂的狀態。你在自己的電腦寫好說明，組員要去哪裡看？他怎麼知道哪幾行要討論？

> **今天交出去的東西**是一個你自己建立的 GitHub Pull Request（PR，合併請求）。另一位同學能在裡面讀到你的三行定義，並指出哪一行說明何時可以算完成。

## Roadmap

```mermaid
flowchart LR
    A["在工作分支寫說明"] --> B["add 選內容"]
    B --> C["commit 存成本機版本"]
    C --> D["push 上傳分支"]
    D --> E["開 PR，請同學看差異"]
```

| 完整課程會練到什麼 | 你怎麼證明自己做到了 |
| --- | --- |
| 把一次改動存成有理由的版本 | 指出提交編號，讀出這筆提交改了哪個檔案 |
| 讓別人檢查改動，同時保留主分支的版本 | 提供自己的 PR 網址，讓同學在 Files changed 找到指定的一行 |
| 按錯誤發生的時間選回復方式 | 比較回復前後的檔案與歷史，指出哪一次多了一筆提交 |
| 審查同學的成果，合併後取回最新版 | 留下有具體觀察的 Review，在本機 main 確認合併的結果 |

## 課前｜把自己的 GitHub 練習庫準備好

第一次使用請先完成[安裝、登入與解壓縮](https://github.com/robylin829/git-team-practice/blob/main/docs/00-環境準備.md)，再依[學生操作手冊第 1、2 關](https://github.com/robylin829/git-team-practice/blob/main/docs/01-學生操作手冊.md)建立第一筆提交、上傳自己的私有庫。和搭檔互邀協作者並接受邀請。試教當天從這裡接手，每人打開自己專案的 PowerShell 7。

```powershell
git status --short --branch
git remote -v
Get-Content task-status.txt
Test-Path status-guide.txt
gh auth status
```

**起點**：目前是 `main`，下面沒有變更檔案，`origin` 網址是自己的練習庫。狀態檔顯示 `todo`，下一行顯示 `False`，gh 登入自己的帳號。請搭檔打開你的儲存庫，看到 README 就算權限就緒。若已經做過這堂課，用新的練習副本與新庫名重做。

## 30 分鐘實作｜從一個檔案到一個 PR

### ① 預測，開一條工作分支（0–6 分）

和搭檔各猜一次：「如果我只在電腦上存好一個版本，你現在重新整理 GitHub，會看到新檔嗎？」先留下答案，等第 ④ 步回來核對。

```powershell
git switch -c feat/task-status
git branch --show-current
```

看到 `feat/task-status` 就停。接下來的提交會記在這條分支，`main` 留在原本的版本。

### ② 把小組約定寫進檔案（6–10 分）

下面三句是範例。把第三行改成你們能實際檢查的條件，例如「另一位組員能開啟簡報並核對引文」。保留每行開頭的英文名稱，整個區塊一次貼入。

```powershell
@'
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：另一位組員已讀過初稿並確認引用來源。
'@ | Set-Content -LiteralPath status-guide.txt -Encoding utf8
Get-Content status-guide.txt
git status --short
```

找到你寫的第三句。看到 `?? status-guide.txt` 代表 Git 發現了新檔，還沒把它列入下一次提交。

### ③ 選好內容，存成本機版本（10–16 分）

```powershell
git add -- status-guide.txt
git diff --staged -- status-guide.txt
```

找出以 `+done` 開頭的那一行，讀給搭檔聽。這就是待提交的內容。若想改字，重新執行上一段寫檔指令，改完再執行一次 `git add` 和 `git diff --staged`。畫面停在 `(END)` 時按 `q`。

```powershell
git commit -m '定義三種進度，讓組員能判斷報告是否完成'
git log -1 --oneline
git status --short
```

記下 log 最左邊的短編號（SHA）。最後一行指令通常沒有輸出，表示目前沒有待提交的修改。現在回到自己 GitHub repo 的分支選單，找找 `feat/task-status`，記下你看到什麼。

### ④ 讓搭檔在 GitHub 找到同一筆提交（16–21 分）

```powershell
git push -u origin feat/task-status
gh repo view --web
```

在 GitHub 的分支選單選 `feat/task-status`，打開 `status-guide.txt`。點提交紀錄，將最新編號和你剛才記的 SHA 比對。再切回 `main`，看看它的檔案清單。告訴搭檔：「我在哪個動作之後看到了遠端分支？哪個分支目前有說明檔？」

### ⑤ 開 PR，請一個人讀你的第三行（21–27 分）

先說出方向：想把 `feat/task-status` 的修改合進 `main`。因此目的地（base）是 main，提供修改的分支（head）是 feat/task-status。

```powershell
gh pr create --base main --head feat/task-status --title '請確認小組的進度定義' --body '我補上三種進度。請讀 status-guide.txt 的 done 一行，指出誰要做什麼才能算完成。'
gh pr view feat/task-status --web
```

把 PR 網址給搭檔。搭檔點 **Files changed**，找到新增的第三行，回到 **Conversation** 寫下「照這一行，我會等＿＿做完＿＿才標成 done」，按 **Comment**。交換角色。若條件說不清楚，請指出缺了誰或哪個動作。先讓 PR 保持 **Open**，完整課程還會在這裡做正式審查。

### ⑥ 離場題（27–30 分）

1. 把自己的 **PR 網址、提交短編號、搭檔讀到的完成條件**寫在一起。對照第 ① 步，圈出哪個動作讓搭檔第一次能讀到分支。
2. 換個情境：明天你把第三行改得更清楚，又做了一筆 commit。搭檔打開同一個 PR 卻還看到舊句子。你下一步會輸入什麼？做完後到哪裡確認？

:::info
如果你在 GitHub 看不到新檔，照順序核對三件事：`git remote -v` 的擁有者、`git branch --show-current` 的分支名、網頁上的分支選單。搭檔看到 404 時，先確認他登入自己的帳號且已接受私有庫邀請。
:::

## 接著上完整課｜回復、審查與合併

1. 保留剛才的分支與 Open PR。開啟[學生手冊第 4～6 關](https://github.com/robylin829/git-team-practice/blob/main/docs/01-學生操作手冊.md)，在 `task-status.txt` 比較工作檔、暫存區與提交。備份後練習 `restore`，再把故意做錯的提交推上分支，用 `revert` 修回 `todo`。記下兩次回復對 SHA 的影響。
2. 跑第 7 關的檢查並產生 `PR-DRAFT.md`。**你已經有 PR**，在原本的 PR 更新驗證結果即可。用下面兩行接替手冊的 `gh pr create`。

```powershell
gh pr edit feat/task-status --body-file PR-DRAFT.md
gh pr view feat/task-status --web
```

3. 依[雙人協作手冊](https://github.com/robylin829/git-team-practice/blob/main/docs/02-雙人協作.md)下載搭檔的分支、實測、提交正式 Review。作者依回饋修正，待對方核准後做第 8～9 關，合併並同步 main。用[繳交表](https://github.com/robylin829/git-team-practice/blob/main/SUBMISSION.md)整理兩個人的協作證據。
