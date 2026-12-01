---
title: Git 與 GitHub｜追蹤小組報告的修改
type: slide
slideOptions:
  theme: white
  transition: slide
  slideNumber: true
---

# Git 與 GitHub

## 追蹤小組報告的修改

從一個文字檔到第一個 Pull Request

---

## 到底要交哪一版？

```text
校園改善提案.docx
校園改善提案_補圖.docx
校園改善提案_final.docx
校園改善提案_final_小組版.docx
```

**你怎麼確認哪一版補了圖片來源？**

----

## 這次練習的任務

小組正在準備校園改善提案。

有人說報告「好了」。你想確認哪件事做完了？

> 先把三種進度寫成大家都能檢查的條件。

[專案任務與驗收](https://github.com/robylin829/git-team-practice/blob/main/PROJECT.md)

---

## Git 和 GitHub 放了什麼？

| Git | GitHub |
| --- | --- |
| 在電腦記錄版本和差異 | 在網路上保存已推送的分支 |
| 用提交編號追蹤改動 | 讓組員在 PR 裡讀差異、討論 |

今天用文字檔練習。看得出版本差異就能開始。

----

## 版本會經過哪些地方？

```text
檔案 ──add──> 暫存區 ──commit──> 本機版本
                               │
                              push
                               ↓
                        GitHub 工作分支
```

每一站都可以用指令或網頁檢查。

---

## 示範｜基準與工作分支

`main` 是小組目前採用的版本。

```powershell
git switch -c feat/task-status
git branch --show-current
```

工作分支用來記錄我們要提出的規則。

----

## 示範｜寫下三種進度

`status-guide.txt`

```text
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：已核對簡報中的圖片來源。
```

看到 `?? status-guide.txt`，表示 Git 找到一個新檔。

----

## 示範｜先看差異，再提交

```powershell
git add -- status-guide.txt
git --no-pager diff --staged
```

找到 **+done**。這就是下一筆提交要收進的內容。

```powershell
git commit -m '定義三種進度，讓組員能判斷報告是否完成'
git log -1 --oneline
```

把短 SHA 記下來。

----

## 暫停預測

### commit 完成了。

重新整理 GitHub，找得到工作分支嗎？

先猜，再打開分支選單核對。

----

## 示範｜推送同一筆提交

```powershell
git push -u origin feat/task-status
gh repo view --web
```

1. 在工作分支開新檔，比對短 SHA。
2. 切回 `main`，比較檔案清單。

----

## 示範｜把修改送成一個 PR

| 誰提供改動 | 誰接收改動 |
| --- | --- |
| head：`feat/task-status` | base：`main` |

開啟 PR 後，到 **Files changed** 找到 `done`。

你能從這行看出報告何時可以交嗎？

---

## 換你操作

### 在你的實作庫做一次

**11–27 分**　請用你的終端機和 GitHub 頁面。

[跟著四個實作步驟](https://github.com/robylin829/git-team-practice/blob/main/teaching/student.md)

----

## Step 1　工作分支與三行說明

確認分支是 `feat/task-status`。

讀出你的 `done`。你寫的是一件看得出有沒有完成的事嗎？

----

## Step 2　差異與短 SHA

`add` 後先看 staged diff。指出 **+done**，確認後再提交。

用 `git log -1 --oneline` 記下短 SHA。

----

## Step 3　從 GitHub 查證

推送工作分支。打開新檔，對照你的短 SHA。

**哪一個動作讓 GitHub 找到了它？**

----

## Step 4　第一個 Open PR

1. 核對工作分支與 `main` 的方向。
2. 到 **Files changed** 指出新增的 `done`。
3. 和講師說明這一行的驗收條件。

---

## 離場題

你又做了一筆 commit，原本的 PR 還是舊句子。

**下一個指令是什麼？你要在哪裡確認？**

出示你的 **短 SHA、Open PR、Files changed**。

---

## 課前 Demo｜在 GitHub 開一個自己的庫

1. 新建 **Private** 儲存庫並加入 README。
2. 在 GitHub 的 **Code** 選 **HTTPS**，複製網址。
3. 到終端機抓一份本機副本。

[課前建立與 clone 的完整指令](https://github.com/robylin829/git-team-practice/blob/main/teaching/prepare.md)

----

## clone 讓本機接上 GitHub

```powershell
git clone "$labRepoUrl" "$labFolder"
Set-Location -LiteralPath $labFolder
git remote -v
```

變數由課前指令設定。以 `origin` 網址確認這是你的練習庫。

----

## 接續課程｜合併後更新本機

```powershell
git switch main
git pull --ff-only origin main
```

PR 合併後執行，再看 `main` 上是否出現說明檔。

課後還可以在同一個專案練習 `restore`、`revert` 和同儕 Review。

---

## 參考與教材

- [參考簡報：資訊之芽 Git](https://hackmd.io/@VLvbo_-_QjqwJnUcuKdxSQ/ByuWMfQO2#/0/1)
- [專案教材庫](https://github.com/robylin829/git-team-practice)
- [Git 官方文件：clone](https://git-scm.com/docs/git-clone)
- [HackMD 投影片模式](https://hackmd.io/s/how-to-create-slide-deck-tw)
