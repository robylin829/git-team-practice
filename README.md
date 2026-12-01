# Git × GitHub 零基礎協作練習

適合：從未學過程式的大學生。使用 Windows＋PowerShell 7，以純文字檔完成真正的 GitHub 協作，不需要寫程式，也不用安裝 Node.js。

教材庫提供起始檔。選 **Code → Download ZIP** 解壓縮後，依課前指令在 GitHub 建自己的私有庫，再將它 clone 下來。[教材庫](https://github.com/robylin829/git-team-practice)

情境是「校園生活改善提案」。你用 Git 記錄進度規則，推送並開 Pull Request（PR），再去 GitHub 確認這次到底改了哪一行。[專案設計與驗收](PROJECT.md)

## 從這裡開始

**30 分鐘一對一試教**由講師先示範，接著助教自己操作到開 PR。三份 Markdown 可匯入 HackMD。[投影片](teaching/slides.md) · [學生講義](teaching/student.md) · [授課者講稿與問答集](teaching/rehearsal.md)

1. 課前在 GitHub 建自己的儲存庫，clone 並推上基準檔。[課前準備](teaching/prepare.md)
2. 依學生講義從建立工作分支做到開 PR，出示短 SHA、Open PR、與 Files changed 的新增行。
3. 完整課程可接續學習回復、Review、合併與同步。先閱讀手冊開頭的銜接說明，再從第 4 關接續。[學生操作手冊](docs/01-學生操作手冊.md) · [雙人協作](docs/02-雙人協作.md) · [完整課繳交表](SUBMISSION.md)

遇到問題先看 [排錯手冊](docs/03-排錯手冊.md)；上課時可搭配 [指令小抄](docs/04-指令小抄.md)。教師備課請看 [教師手冊](docs/05-教師手冊.md)。

## 做完會留下什麼

- 一個自己擁有的 GitHub 私有儲存庫。
- `main` 與 `feat/task-status` 分支，以及有原因的 Commit。
- 一筆刻意製造的錯誤提交，和一筆 `revert` 修正紀錄。
- 一個由同學 Review、已合併的 PR。
- 在同學儲存庫留下的實際 Review，及自己的驗證紀錄。

## 專案內容

```text
git-team-practice/
├── README.md                     課程入口
├── task-status.txt               任務狀態，起始值 todo
├── team-plan.md                  校園改善提案任務單
├── PROJECT.md                    專案設計與驗收
├── SUBMISSION.md                 個人繳交表範本
├── .gitignore                    不上傳備份、個資與登入資料
├── .gitattributes                統一文字換行
├── .github/pull_request_template.md
├── teaching/                     投影片、課前準備、講義與講稿
└── docs/                         完整課操作、協作、排錯與教師手冊
```

`status-guide.txt` 會由你在工作分支建立。從 clone 建好基準後，沿用同一個實作庫進行後續練習。

## 操作約定

- 所有指令使用 **PowerShell 7**，不是 CMD 或 Git Bash；macOS／Linux 學生請由教師先協助調整檔案操作指令，Git／gh 指令相同。
- 指令一段一段執行，出錯就停下；不要一次貼完整份教材。
- 只操作這份專案的副本；密碼、Token、姓名學號及私人檔案不要提交。
- 需要刪除檔案時，先用檔案總管移到垃圾桶；無法移入時停止並請教師協助。練習不需要刪除任何檔案或分支。

## 教材來源

由版本檔名的情境切入，再帶入 GitHub 建庫和 clone。沿用版本控制、單一目的提交與 PR 的教學重點。[資訊之芽 Git 簡報](https://hackmd.io/@VLvbo_-_QjqwJnUcuKdxSQ/ByuWMfQO2#/0/1) · [原 Git／GitHub 課程](https://hackmd.io/UNOduc7MTTiZYFzy9pgdsw) · [參考與驗證](docs/06-參考與驗證.md)
