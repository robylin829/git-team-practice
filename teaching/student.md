# Git 與 GitHub｜從本機提交到第一個 PR

這是 30 分鐘的一對一實作。前半段由講師完成一次完整示範，後半段由你照指示在自己的練習庫操作。最後出示自己的 Open PR、提交短 SHA，以及你從差異讀到的完成條件。

## 課前準備

在 Windows 的 PowerShell 7 安裝 Git 與 GitHub CLI，登入自己的 GitHub 帳號。依環境手冊和學生操作手冊第 1、2 關，解壓縮一份教材、建立本機 `main`，並上傳到自己的私有練習庫。講師與你各用一個練習庫。

- [環境準備](https://github.com/robylin829/git-team-practice/blob/main/docs/00-環境準備.md)
- [學生操作手冊第 1、2 關](https://github.com/robylin829/git-team-practice/blob/main/docs/01-學生操作手冊.md)

```powershell
gh auth status
git status --short --branch
git remote -v
git branch --all
Get-Content -LiteralPath task-status.txt
Test-Path -LiteralPath status-guide.txt
```

確認目前在 `main`，工作目錄乾淨，`origin` 指向你的練習庫，`task-status.txt` 顯示 `todo`，最後一行顯示 `False`。瀏覽器先打開自己的 GitHub 練習庫。若重做，先準備新的練習副本與新的私有庫。

## 0–11 分｜先看一次完整示範

開場先想：「小組有人說報告『好了』，誰查過什麼，才算真的完成？」講師會用三行文字訂出進度定義，示範從建立分支到在 GitHub 開 PR。注意三個畫面：

1. 講師完成 `commit`，記下短 SHA，再到 GitHub 找工作分支。
2. 講師完成 `push`，在 GitHub 的工作分支找到同一筆提交。
3. 講師開 PR，從 **Files changed** 找到新增的 `done` 定義。

## 11–14 分｜換你操作：開分支，寫進度定義

```powershell
git switch -c feat/task-status
git branch --show-current
```

確認顯示 `feat/task-status`。建立檔案時整段貼上，第三句可換成你能實際檢查的條件。

```powershell
@'
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：已核對簡報中的圖片來源。
'@ | Set-Content -LiteralPath status-guide.txt -Encoding utf8
Get-Content -LiteralPath status-guide.txt
git status --short
```

看到 `?? status-guide.txt`，表示 Git 找到新檔。用自己的話讀出 `done` 的完成條件。

## 14–18 分｜檢查要提交的內容

```powershell
git add -- status-guide.txt
git --no-pager diff --staged -- status-guide.txt
```

指出 `+done` 這一行。確認內容後再提交。

```powershell
git commit -m '定義三種進度，讓組員能判斷報告是否完成'
git log -1 --oneline
```

記下最左邊的短 SHA。看一次 GitHub 的分支選單，確認此時能否找到 `feat/task-status`。

## 18–22 分｜推送並比對

```powershell
git push -u origin feat/task-status
gh repo view --web
```

在 GitHub 選 `feat/task-status`，開啟 `status-guide.txt` 並核對提交短 SHA。切回 `main` 比較兩個分支的檔案清單。

## 22–27 分｜開 PR，自己讀差異

先說出方向：從 `feat/task-status`（head）向 `main`（base）提出修改。

```powershell
gh pr create --base main --head feat/task-status --title '請確認小組的進度定義' --body '補上 todo、doing、done 三種進度。請在 Files changed 檢查完成條件。'
gh pr view feat/task-status --web
```

在自己的 PR 打開 **Files changed**，指出 `done` 一行，向講師說明需要完成哪項檢查。若 PR 已開，可直接用 `gh pr view feat/task-status --web` 回到原頁。

## 27–30 分｜離場題

- 向講師出示 Open PR、提交短 SHA 及 Files changed 的新增行。
- 想像你在同一條分支又做了一筆 commit，原本的 PR 還是舊句子。你下一步會用什麼指令？你到哪裡確認更新？

:::info
看不到新檔時，先核對 `git remote -v`、目前分支、網頁上選的分支。遇到權限錯誤，核對登入帳號與庫的擁有者。
:::

## 延伸練習

可保留這個 Open PR，接著做學生操作手冊第 4–6 關，練習 `restore` 與 `revert`。完成第 7 關的檢查和 `PR-DRAFT.md` 後，更新原 PR 說明：

```powershell
gh pr edit feat/task-status --body-file PR-DRAFT.md
gh pr view feat/task-status --web
```

正式課程如果有組員，可接續[雙人協作手冊](https://github.com/robylin829/git-team-practice/blob/main/docs/02-雙人協作.md)，再合併與同步。
