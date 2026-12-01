---
title: Git 與 GitHub｜哪一版才是最新版？
type: slide
slideOptions:
  theme: white
  transition: fade
  slideNumber: true
---

# Git 與 GitHub

### 哪一版才是最新版？

校園改善提案｜30 分鐘一對一試教

---

## 課前準備

1. 在 GitHub 建立含 README 的私有庫。
2. 從 **Code → HTTPS** 複製網址，用 `git clone` 取回本機副本。
3. 推送起始檔，確認 GitHub 的 `main` 讀得到 `todo`。

[建庫、clone 與起始檔指令](https://github.com/robylin829/git-team-practice/blob/main/teaching/prepare.md)

---

## 你剛寫完第一版報告

```text
校園改善提案.docx  ← 初稿
```

----

## 同學補了圖片

```text
校園改善提案.docx
校園改善提案_補圖.docx  ← 新版
```

----

## 交件前，資料夾變成這樣

```text
校園改善提案.docx
校園改善提案_補圖.docx
校園改善提案_final.docx
校園改善提案_final_小組版.docx
```

**哪一版核對過圖片來源？你怎麼查？**

----

## 只看檔名，很難回答

如果每次修改都留一筆紀錄，就可以查：

- 這一版改了哪幾行？
- 為什麼要改？
- 同學在 GitHub 看得到哪一版？

---

## Git 與 GitHub 各做什麼？

- **Git** 在本機記錄改了什麼、為什麼改。
- **GitHub** 讓組員看得到上傳的版本，並在 PR 裡討論修改。

這次用 `status-guide.txt` 訂出能檢查的完成條件。

----

## 改動現在在哪裡？

```text
檔案   ── add ──> 暫存區
暫存區 ─ commit ─> 本機提交
本機   ── push ──> GitHub 工作分支
```

PR 用來比較工作分支與 `main`，提出合併。

---

## 今天會用到的指令

1. `git clone`　把練習庫抓到電腦（課前）
2. `git status`　看分支和檔案狀態
3. `git switch -c`　開工作分支
4. `git add`、`git diff --staged`　選入並檢查改動
5. `git commit`、`git log`　留下版本、找到短 SHA
6. `git push`　把分支送上 GitHub
7. `gh pr create`　提出合併請求

----

## 先看我做一次

**0–11 分｜開場與示範**　新增三行進度定義，把修改送成一個 PR。

看畫面上的分支、`+done` 和短 SHA。等我示範完，再換你操作。

---

## 開一條分支來寫規則

```powershell
git switch -c feat/task-status
git branch --show-current
```

現在應顯示 `feat/task-status`。`main` 留著原來的進度。

----

## 寫進度說明

`status-guide.txt`

```text
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：已核對簡報中的圖片來源。
```

**你會怎麼確認 done？**

[可直接貼上的寫檔指令](https://github.com/robylin829/git-team-practice/blob/main/teaching/student.md)

----

## Git 有看到新檔嗎？

```powershell
git status --short
```

```text
?? status-guide.txt
```

兩個問號表示新檔還沒被 Git 追蹤。

----

## 看下一筆要存什麼

```powershell
git add -- status-guide.txt
git --no-pager diff --staged
```

在差異中找到 **+done**。

----

## 記下這次修改

```powershell
git commit -m '定義三種進度，讓組員能判斷報告是否完成'
git log -1 --oneline
```

記下最左邊的短 SHA。稍後用這個編號找同一筆提交。

----

## 先猜一下

### 我已經 commit 了。

現在重新整理 GitHub，你找得到這條工作分支嗎？

---

## 推送後，再看一次

```powershell
git push -u origin feat/task-status
gh repo view --web
```

1. 在 GitHub 選工作分支，核對同一個短 SHA。
2. 切回 `main`，看看哪一邊有說明檔。

----

## 要把修改提議合到哪裡？

**head**　提出修改的 `feat/task-status`

**base**　接收修改的 `main`

```powershell
gh pr create --base main --head feat/task-status `
  --title '請確認小組的進度定義' `
  --body '補上 todo、doing、done 三種進度。請在 Files changed 檢查完成條件。'
gh pr view feat/task-status --web
```

----

## 別人要去哪裡看改了什麼？

1. 找到你的 **Open** PR。
2. 點 **Files changed**。
3. 指到新增的 `done`，說出報告何時算完成。

---

## 換你做一次

**11–27 分｜助教跟做**

先確認 `origin` 是你的實作庫。依序做到：

1. 開工作分支，寫三行進度。
2. 看暫存差異，提交並記下短 SHA。
3. 推送，去 GitHub 核對。
4. 開 PR，讀出你的改動。

[學生講義與全部指令](https://github.com/robylin829/git-team-practice/blob/main/teaching/student.md)

---

## 離場題

**27–30 分｜出示結果**

你又存了一筆 commit，原 PR 還是舊句子。

**下一個指令是什麼？到哪裡驗證？**

最後出示 **短 SHA、Open PR、Files changed 的新增行**。

---

## 合併後怎麼取得最新版？

```powershell
git switch main
git pull --ff-only origin main
```

這是正式課的延伸。回到本機的 `main`，找新合進來的檔案。

---

## 課程資料

- [專案任務與驗收](https://github.com/robylin829/git-team-practice/blob/main/PROJECT.md)
- [試教講稿與助教問答](https://github.com/robylin829/git-team-practice/blob/main/teaching/rehearsal.md)
- [Git 官方手冊](https://git-scm.com/docs)
- [參考簡報：資訊之芽 Git & GitHub](https://hackmd.io/@-TyNLpH6RM-50upth1_LeQ/BkEB1J_rc#/8/2)
