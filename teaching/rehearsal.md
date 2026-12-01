# Git / GitHub 助教試教講稿
## 用 VS Code 從本機提交做到第一個 PR

**30 分鐘一對一試教。** 你先用 VS Code 的圖形介面完成開分支、寫檔、暫存、提交與推送，再到 GitHub 網頁開 PR。助教看完一輪後，在另一個實作庫照同樣的順序跟做。學生講義的 Step 1–4 用來對照指令，也可作為備援。[學生講義](https://github.com/robylin829/git-team-practice/blob/main/teaching/student.md)

## 課前準備（不計入 30 分鐘）

- **先建庫、clone、推上起始檔。** 講師與助教各準備一個私有練習庫與本機資料夾。兩邊都留在乾淨的 `main`，確認 GitHub 有值為 `todo` 的 `task-status.txt`。工作分支 `feat/task-status` 和 `status-guide.txt` 留到試教才建立。[課前完整操作](https://github.com/robylin829/git-team-practice/blob/main/teaching/prepare.md)
- 裝好 VS Code、Git，預先設定提交署名並確認 GitHub 推送權限。用 **File → Open Folder** 開啟已 clone 的資料夾，按 `Ctrl+Shift+G` 開 **Source Control**，確認左下角顯示 `main`。先開好相對應的 GitHub 庫頁面。
- 共用一台電腦時，各用一個 VS Code 視窗開示範庫和實作庫。交棒時先核對資料夾名稱及遠端 `origin`。彩排另用一個庫，並保留一張完成的 PR 畫面，以備連線中斷。
- 先開好 HackMD 的 VS Code 圖形操作投影片。需要說明入口時先指畫面，再切到 VS Code 操作。[VS Code 圖形操作投影片](https://hackmd.io/@robylin/ryWaJr3JQg#/8)

## 30 分鐘流程

| 時間 | 誰操作 | 小目標 | 到這段結束時 |
| --- | --- | --- | --- |
| 0–3 分 | 你提問，助教回答 | 說出一個驗收條件 | 助教說出一個完成條件，預測 commit 後的 GitHub 畫面。 |
| 3–11 分 | 你完整示範 | 看懂從分支到 PR | 3–9 分用 VS Code，9–11 分在 GitHub 開 PR。 |
| 11–14 分 | 助教用 VS Code | 建立工作分支 | 在自己的工作分支寫好三行內容。 |
| 14–18 分 | 助教用 VS Code | 確認要提交的改動 | 在暫存差異找到新增的 done，提交並記下短 SHA。 |
| 18–22 分 | 助教用 VS Code 推送 | 核對遠端提交 | 到 GitHub 工作分支找到同一筆提交。 |
| 22–27 分 | 助教用 GitHub 網頁 | 讀出 PR 的改動 | 開出 Open PR，從 Files changed 指出完成條件。 |
| 27–30 分 | 助教回答，你回饋 | 說出下一步 | 說出如何把下一筆提交送到同一個 PR。 |

## 0–3 分｜開場與預測

**你說**

> 「小組說『報告好了』，你要看誰檢查過什麼，才敢交？等一下我會先在 VS Code 跑一遍。請先猜，我按完 Commit，重新整理 GitHub，會看到新分支嗎？」

**你展示**

用報告檔名的投影片開場。接著顯示 GitHub 的 `main` 和 `todo`，讓助教回答一個可查驗的條件和一個預測。先記下他的答案，推送前後再核對。

## 3–11 分｜你先完整示範一輪

### 3–5 分｜VS Code 開分支、寫檔

**你說**

> 「左下角現在是 main。我先開一條工作分支，讓進度規則留在這條分支上。最後一行寫清楚：圖片來源核對完成，才算 done。」

**你操作**

1. 點左下角的 **main → Create new branch…**，輸入 `feat/task-status`。指給助教看左下角的名稱已切換。
2. 從 Explorer 新建 `status-guide.txt`，寫好三行並按 `Ctrl+S`。指給助教看 Source Control 的 **Changes** 裡出現檔案，`U` 代表尚未追蹤。

```text
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：已核對簡報中的圖片來源。
```

### 5–7 分｜VS Code 看差異、暫存、提交

**你說**

> 「我先看檔案內容。點檔案旁的加號，等同 git add。接著在 Staged Changes 看到的內容，才會進這筆 Commit。」

**你操作**

1. 在 **Changes** 點檔名確認文字，按檔案旁的 **＋**。再點 **Staged Changes** 裡的同一檔，指出新增的 `done`，確認待提交只有這個檔案。
2. 在訊息欄輸入「定義三種進度，讓組員能判斷報告是否完成」，按 **Commit**。在 **Source Control Graph** 找到這筆記錄。需要顯示短 SHA 時，在 VS Code 的終端機跑一次 `git log -1 --oneline`。
3. 刷新 GitHub 的分支選單，確認還找不到 `feat/task-status`。停在這裡，請助教對照開場的預測。

### 7–9 分｜VS Code 推送，GitHub 查證

**你說**

> 「剛才的 Commit 已經存在電腦。現在按 Publish Branch，把這一條分支送到先前設定的 GitHub 庫。」

**你操作**

在 **Source Control** 按 **Publish Branch**。若出現遠端選單，選 `origin`。重新整理 GitHub，在分支選單切到 `feat/task-status`，從檔案清單上方的 **Commits** 找到剛才的短 SHA，再看說明檔。切回 `main` 給助教比較。

### 9–11 分｜GitHub 網頁開 PR

**你說**

> 「現在組員看得到分支了。我要把這個改動提議合入 main。來源是 feat/task-status，接收的是 main。」

**你操作**

1. 在工作分支頁點 **Compare & pull request**。若沒有提示，從 **Pull requests → New pull request** 進入。
2. 確認 **base: main**、**compare: feat/task-status**，輸入標題「請確認小組的進度定義」和一句改動原因，再按 **Create pull request**。
3. 到 **Files changed** 指出新增的 `done`。口述「圖片來源核對完才算完成」，讓 PR 停在 **Open**。

## 11–27 分｜交棒，助教自己跟做

你在旁邊依序給指示。每段先讓助教自己找到按鈕並說出結果，卡住時再指他要看的位置。

### 11–14 分｜Step 1，開分支、寫檔

**你說**

> 「換你操作。請先念出你的實作資料夾，確認左下角是 main。點分支名稱開 feat/task-status，再從 Explorer 建立 status-guide.txt。最後一句可以用範例，或換成你能檢查的條件。」

**助教做，你看**

確認左下角顯示 `feat/task-status`，他已存下三行內容，並能在 **Changes** 找到 `status-guide.txt`。還沒看到檔案時，先問「你有存檔嗎？現在開的是哪個資料夾？」

### 14–18 分｜Step 2，檢查再提交

**你說**

> 「先點開檔案看內容。請按這個檔案旁的加號，接著在 Staged Changes 指給我看，哪一行定義了完成條件？確認後寫理由，按 Commit。」

**助教做，你看**

助教說出這筆只會提交說明檔，提交後在 **Source Control Graph** 找到記錄，用 `git log -1 --oneline` 記下自己的短 SHA。他先刷新 GitHub，說出為何還沒看到工作分支。若暫存後又改寫檔案，引導他重新按 **＋** 並核對暫存差異。

### 18–22 分｜Step 3，推送並比對

**你說**

> 「請按 Publish Branch，再到自己的 GitHub 庫切到工作分支。把剛才的短 SHA 跟網頁上那筆比對。切回 main 時，你看見什麼？」

**助教做，你看**

助教完成首次推送，找到相同 SHA，並指出工作分支有說明檔。若找不到，先核對網頁上的庫和分支，以及 VS Code 左下角的分支名稱。

### 22–27 分｜Step 4，開 PR、指出改動

**你說**

> 「請在 GitHub 開 PR。先說從哪一條分支合到哪一條，再核對 base 和 compare。打開 Files changed，指著 done 用自己的話說，你會怎麼確認報告可以交？」

**助教做，你看**

助教親手開出 **Open** PR，核對方向並說出完成條件。你依他實際寫的內容給一句回饋。若找不到黃色提示，指他進 **Pull requests → New pull request**，先選 base `main`、compare `feat/task-status`。

## 27–30 分｜驗收與離場題

**27–28 分**　核對短 SHA、Open PR 和 **Files changed** 新增的 `done`。

**28–29 分，你問**

> 「隔天你在同一條分支又按了一次 Commit，但原本的 PR 仍顯示舊句子。你要點哪個按鈕？去哪裡驗證？」

預期助教回答在 **Source Control → … → Push** 上傳，或執行 `git push`，再回同一個 PR 的 **Commits** 或 **Files changed** 核對新改動。

**29–30 分**　給一句回饋。若只答刷新頁面，追問「新版目前存在哪裡？」留時間讓助教補答或提問。

## 卡住時用哪個備援？

| 狀況 | 先處理哪一步 |
| --- | --- |
| Source Control 沒看到練習庫 | 確認 **File → Open Folder** 選的是 clone 下來的資料夾，用 `git status --short --branch` 核對。 |
| VS Code 的操作入口不好找 | 只切換當前步驟到學生講義的指令。先看現在的分支、暫存和推送進度，再繼續。 |
| 登入或推送卡住 | 先核對 GitHub 帳號與 `git remote -v`；連線中斷時保留本機提交，用彩排畫面練判讀，恢復後補做遠端操作。 |
| 示範時間不足 | 直接沿用三行文字範例，縮短切換畫面的講解。保留助教自己的操作與離場題。 |

## 助教可能追問與答法

**1. 為什麼建庫和 clone 放課前？**  
先讓兩邊從相同狀態開始。30 分鐘留給版本控制、遠端查證及助教跟做。

**2. 為什麼從「報告好了」開始？**  
助教先提出一個可查驗的條件，接著能在本機差異和 PR 追蹤同一行。

**3. 為什麼先完整示範，再交給助教？**  
先把每個按鈕和操作結果連在一起。助教接手後能從自己的畫面判斷下一步，我也能看到他卡在哪裡。

**4. 為什麼用兩個練習庫？**  
示範會留下分支和 PR。另開一個實作庫，助教可以從相同基準走完一輪。

**5. 改一個文字檔，為什麼還要開分支？**  
讓 main 保留共同基準，工作分支記錄提案。推送後可以直接切換分支比對。

**6. 為什麼按 ＋ 之後還要看 Staged Changes？**  
加號選入當下的版本。再看一次暫存差異，可以確認提交會收進正確的檔案與那一行。

**7. 為什麼 commit 後、push 後都回 GitHub 看？**  
前一次看工作分支還在本機，後一次用相同短 SHA 驗證已送上遠端。

**8. 為什麼開 PR 前要先說來源和目標？**  
compare 是提供改動的工作分支，base 是準備接收改動的 main。先說出方向再送出，可避免開錯目標。

**9. 只有一位助教，怎麼驗收他會讀 PR？**  
請他自己指出 Files changed 的 done 並口述完成條件。我看他的操作畫面回饋。

**10. 為什麼停在 Open PR？**  
試教的成果是能提出提案並讀懂差異。這個 PR 也能接續用來練審查和合併。

**11. 怎麼知道他理解了？**  
先看他實際做出的 SHA、PR 和差異，再用第二筆提交的情境問他該按什麼和如何查證。

**12. 為什麼 restore、revert 和正式 Review 放在延伸課？**  
先做出一筆本機提交和一個遠端提案，下一段就能用這些紀錄練習回復、修正和審查。

**13. 為什麼用 VS Code 操作，講義仍保留指令？**  
介面讓初學者看得到檔案從 Changes 進入 Staged Changes。指令是同一個 Git 動作的對照，也能在找不到按鈕時接著做。

**14. Publish Branch、Push、Sync Changes 有何差別？**  
Publish Branch 首次把工作分支送到原有遠端並設定追蹤。Push 上傳後續提交。Sync Changes 先拉取再推送，會多一個整合遠端變更的動作。

[VS Code 原始碼控制](https://code.visualstudio.com/docs/sourcecontrol/overview) · [暫存與提交](https://code.visualstudio.com/docs/sourcecontrol/staging-commits) · [Publish Branch、Push 與 Sync](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes) · [GitHub 建立 PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)
