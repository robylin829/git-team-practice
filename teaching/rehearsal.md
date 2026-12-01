# Git / GitHub 助教試教講稿
## 從本機提交到第一個 PR

**試教設定**　30 分鐘。你先在示範庫做完一輪，接著把操作交給助教。助教在另一個實作庫依序操作，最後出示自己的提交與 Open PR。這份講稿跟著新版學生講義的 Step 1–4 走。[對照學生講義](https://github.com/robylin829/git-team-practice/blob/main/teaching/student.md)

## 課前準備

- 開好投影片、學生講義、示範庫的 PowerShell 7、示範庫 GitHub 頁面的 `main`。把終端機字體放大，讓助教看得清楚 `+` 與短 SHA。[HackMD 投影片原稿](https://github.com/robylin829/git-team-practice/blob/main/teaching/slides.md)
- 示範庫與實作庫都先在 GitHub 建庫、clone 到本機，推上基準 `main`。確認 `task-status.txt` 為 `todo`，而且還沒有 `status-guide.txt` 與 `feat/task-status`。[課前準備](https://github.com/robylin829/git-team-practice/blob/main/teaching/prepare.md)
- 各用一台電腦時，兩人各自登入對應的帳號。共用一台時，課前開好分別位在示範庫和實作庫的兩個 PowerShell 視窗，由已登入的教學帳號操作兩個庫。交棒時先用 `git remote -v` 確認切到實作庫。
- 留一份彩排完成的 PR 畫面，以便遇到網路問題時練判讀。彩排和正式演示分開用庫。

## 30 分鐘流程

| 時間 | 誰操作 | 對照講義 | 到這段結束時 |
| --- | --- | --- | --- |
| 0–3 分 | 你提問，助教回答 | 案例與示範概念 | 助教說出一個完成條件，預測 commit 後 GitHub 的畫面。 |
| 3–11 分 | 你完整示範 | 先看示範 | 走完寫檔、暫存、提交、推送、開 PR。 |
| 11–14 分 | 助教跟做 | Step 1／4 | 在工作分支寫好三行內容。 |
| 14–18 分 | 助教跟做 | Step 2／4 | 找到 `+done`，完成提交並記下短 SHA。 |
| 18–22 分 | 助教跟做 | Step 3／4 | 在 GitHub 工作分支核對自己的短 SHA。 |
| 22–27 分 | 助教跟做 | Step 4／4 | 開 Open PR，指出新增的完成條件。 |
| 27–30 分 | 助教回答，你回饋 | 離場題 | 說出如何更新同一個 PR，並找到驗證位置。 |

---

## 0–3 分｜開場與預測

先投影「到底要交哪一版？」讓助教看四個檔名。問他能否從名稱確認哪一版補了圖片來源，再切到「這次練習的任務」。

**你說**

> 「小組有人說報告『好了』。如果今天要交，你會先確認誰檢查過什麼？例如，確認簡報中的圖片都有來源，就是一項可以檢查的條件。今天我們用三行文字訂出進度，讓其他人能在 GitHub 看懂這個規則。」
>
> 「等一下我先做一遍，你只要看畫面。先猜一下，我在電腦上做完 commit，重新整理 GitHub，分支選單會看到什麼？」

**畫面與停點**

先顯示 GitHub 的 `main` 和 `task-status.txt` 的 `todo`。停十秒，請助教說一個完成條件和一個預測。在白板記下「commit 後，GitHub 看得到工作分支嗎？」留到推送前後各驗一次。

---

## 3–11 分｜你示範完整一輪

### 3–5 分｜建立分支與說明檔

**你說**

> 「畫面上的 main 是目前採用的版本。我要提出一個新規則，先建立 feat/task-status 工作分支。現在在這條分支寫三種進度。done 這一行寫的是『已核對簡報中的圖片來源』。這次只新增進度說明。」

**你做**

回到示範庫終端機，貼上講義 Step 1 的兩個區塊。

```powershell
git switch -c feat/task-status
git branch --show-current
```

```powershell
@'
todo：已列出報告工作，還沒開始處理。
doing：已開始蒐集資料或撰寫初稿。
done：已核對簡報中的圖片來源。
'@ | Set-Content -LiteralPath status-guide.txt -Encoding utf8
Get-Content -LiteralPath status-guide.txt
git status --short
```

指給助教看 `feat/task-status`、三行檔案和 `?? status-guide.txt`。說「兩個問號是 Git 發現一個還沒追蹤的檔案」。

### 5–7 分｜檢查暫存差異，再提交

**你說**

> 「add 把這個檔案目前的內容選進下一筆提交。先看差異，這裡的加號表示新增行。看到 +done，而且只有這一個檔案，我就可以提交。提交訊息寫出為什麼要有這三種進度。」

**你做**

先停在差異頁，指到檔名和 `+done`，再貼第二個區塊。

```powershell
git add -- status-guide.txt
git --no-pager diff --staged
```

```powershell
git commit -m '定義三種進度，讓組員能判斷報告是否完成'
git log -1 --oneline
```

把示範的短 SHA 記下來。回網頁重新整理，打開分支選單，指給助教看 `feat/task-status` 還沒出現。

> 「電腦已經有這筆提交。剛才的工作分支現在只在本機，接著看哪個動作會讓它出現在 GitHub。」

### 7–9 分｜推送並查證

**你說**

> 「現在把工作分支推送到 origin。請注意我用同一個短 SHA 查證。找到它之後，我會再切回 main 比較。」

**你做**

```powershell
git push -u origin feat/task-status
gh repo view --web
```

在 GitHub 選 `feat/task-status`，開啟 `status-guide.txt` 並找到相同短 SHA。切回 `main`，展示檔案清單。回應開場的預測。

> 「剛才 commit 時，GitHub 還找不到這條分支。push 後我們找到相同的提交。切回 main，原本的檔案清單還在。」

### 9–11 分｜開 PR，讀新增的那一行

**你說**

> 「我想把工作分支的改動提議合進 main。head 是提供改動的 feat/task-status，base 是接收改動的 main。我先開 PR，這樣就能在 Files changed 檢查差異。」

**你做**

```powershell
gh pr create --base main --head feat/task-status --title '請確認小組的進度定義' --body '補上 todo、doing、done 三種進度。請在 Files changed 檢查完成條件。'
gh pr view feat/task-status --web
```

讓助教看到 Open 狀態與合併方向。點 **Files changed**，指著新增的 `done`，示範如何口述：「這一行表示，簡報中的圖片來源核對完才算完成。」停在 Open PR。

---

## 11–14 分｜交棒，助教做 Step 1

**你說**

> 「我示範完了。現在換你操作，我在旁邊讀指示。先開實作庫的終端機，用 git remote -v 念出你要操作的庫。接著做 Step 1，確認工作分支，再整段貼上寫檔區塊。第三句可以照範例，或換成你能查驗的條件。」

**助教做，你看**

讓助教自己輸入指令。確認 `origin` 指向實作庫，再看他切出 `feat/task-status`、寫出三行並讀到 `?? status-guide.txt`。

**卡住時的提示**

> 「先用 git branch --show-current 看現在在哪一條分支。貼多行指令時，從 @' 到結尾一起貼。」

---

## 14–18 分｜助教做 Step 2，先停在差異

**你說**

> 「先 add，再看 staged diff。暫停一下，請用游標指出哪一行在說完成條件。你看到要提交的是哪個檔案？確認後再 commit，記下你自己的短 SHA。現在刷新 GitHub 的分支清單，工作分支出現了嗎？」

**助教做，你看**

先看助教找出唯一的變更檔 `status-guide.txt` 和 `+done`，再看他提交、記下短 SHA。請他在推送前說出本機有提交、遠端分支還沒出現。

**卡住時的提示**

> 「如果你 add 後又改過文字，重新 add 一次，再讀差異。短 SHA 在 git log 那一行左側。」

---

## 18–22 分｜助教做 Step 3，用短 SHA 核對

**你說**

> 「請推送 feat/task-status，再開你的 GitHub 頁面。從分支選單切到工作分支，找新檔和剛才那個短 SHA。切回 main 比較。哪個動作讓 GitHub 看得到這筆提交？」

**助教做，你看**

助教自己操作終端機和瀏覽器。核對他找到的是自己的工作分支與 SHA，並能說出剛才執行了 `push`。

**卡住時的提示**

> 「先念一次網頁上的儲存庫名稱和分支名，再跟 git remote -v 的結果比對。看看你現在選的是 main 還是工作分支。」

---

## 22–27 分｜助教做 Step 4，開 PR 並解讀

**你說**

> 「你要從哪一條分支把改動提議合進哪一條？說完才貼開 PR 的指令。打開後先核對 Open、head 和 base，再切到 Files changed。請指著 done 用自己的話說，報告完成前要檢查什麼。」

**助教做，你看**

助教自己開 PR，出示 head 為 `feat/task-status`、base 為 `main`，再指到新增的 `done`。用他的實際文字給一句回饋。

> 「你有核對來源和目的地，也能在差異中指出完成條件。這個 PR 可以留著，下一筆改動還能接在同一條分支上。」

**卡住時的提示**

> 「如果指令說這條分支已有 PR，就用 gh pr view feat/task-status --web 開原本那一個。」

---

## 27–30 分｜驗收與離場題

**27–28 分**　核對助教出示的三個證據：提交短 SHA、Open PR、Files changed 裡新增的 `done`。

**28–29 分，你問**

> 「隔天你改了 done，也在同一條工作分支做了第二筆 commit。原 PR 還是舊句子。你下一個指令是什麼？去哪裡確認？」

等助教說完再回饋。答到在同一條工作分支 `git push`，回原 PR 的 **Commits** 或 **Files changed** 查更新，就通過。

**29–30 分**　若助教只說「刷新網頁」，追問「新版現在在哪裡？哪個動作會把它送上 GitHub？」等他補答。答完整就用這分鐘回應助教的設計追問。

## 時間或操作卡關

| 情況 | 當下處理 |
| --- | --- |
| 實作庫登入或權限出錯 | 先用 `gh auth status` 和 `git remote -v` 核對。兩分鐘仍卡住，切到預備好的實作庫，讓助教接著操作。 |
| 網路中斷 | 保留助教的本機提交，用彩排畫面練判讀。連線恢復後補做推送和 PR，屆時再核對遠端成果。 |
| 示範拖到第 11 分鐘 | 縮短網頁切換和講解。交棒後可直接沿用三行範例，留下助教親手操作與離場題的時間。 |
| 助教途中問教學設計 | 用下方問答的一至兩句回應，指回當段要看的證據，再接回操作。 |

## 附錄｜助教可能追問與答法

**1. 為什麼課前就安裝工具與登入？**  
Git 記錄本機版本，GitHub CLI 用指令連到 GitHub。課前先確認兩個庫都能推送，這 30 分鐘才有時間觀察本機提交如何變成遠端提案。

**2. 為什麼從「報告好了」開始？**  
這是助教熟悉的情境。他先提出一個可以查驗的條件，接下來可以在暫存差異、遠端檔案和 PR 追蹤同一行。

**3. 為什麼先完整示範，再交給助教操作？**  
先看一遍，初學者知道每個指令會接到哪個畫面。第二輪讓助教親手做，我從他讀到的分支、差異和 SHA 判斷要提示哪一步。

**4. 為什麼用兩個練習庫？**  
示範時會建立工作分支與 PR。助教用另一個乾淨的實作庫，可以從相同的基準跑完一輪，並留下他這次操作產生的證據。

**5. 只改一個文字檔，為什麼還要開分支？**  
main 是共同基準，工作分支記錄提案。推送後切換兩條分支，助教能親眼看到新檔出現在哪裡。

**6. 為什麼 add 後要看 staged diff？**  
add 選入的是當下的檔案內容。staged diff 讓助教在提交前確認只有預期的檔案和文字。add 後再改檔，就要重新選入新版。

**7. 為什麼 commit 後、push 後都回 GitHub 看？**  
先從 git log 找到本機提交，再確認 GitHub 分支選單還沒有工作分支。推送後才切到遠端工作分支，用同一個短 SHA 驗證 GitHub 收到了這筆提交。

**8. 為什麼開 PR 前要先說 head 和 base？**  
這是提案的方向。head 提供改動，base 接收改動。助教能自己說出來源和目的地，再從網頁核對方向。

**9. 只有一位助教，怎麼確認他會看 PR？**  
助教自己開 PR，從 Files changed 找出 `done` 並口述條件。我看他的畫面核對，當場給一句具體回饋。

**10. 為什麼試教停在 Open PR？**  
本段要驗收的是會建立提案、讀懂差異。Open PR 已可檢查這兩項，也可以作為之後修改或正式審查的起點。

**11. 怎麼確認他學會了？**  
先看他能否出示自己的短 SHA、Open PR 和新增行，再用第二筆提交考他能不能說出 push 和查證位置。第一項是操作成果，第二項是換情境後的判斷。

**12. 為什麼把 restore、revert 和正式 Review 放在延伸課？**  
先讓助教完成一次本機到遠端的流程，後續才有具體的提交與 PR 可以拿來練回復、修正及審查。

[原 HackMD Git／GitHub 教材](https://hackmd.io/UNOduc7MTTiZYFzy9pgdsw)
