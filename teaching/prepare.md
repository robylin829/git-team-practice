# 課前準備｜建立 GitHub 儲存庫並 clone

完成時間建議 15–25 分鐘，安裝另計。試教開始時，你的 GitHub `main` 應該已經有起始檔，終端機也在本機 clone 內。

## 1. 下載教材與登入

從教材庫的 **Code → Download ZIP** 下載教材並解壓縮。接著安裝 Git、GitHub CLI、PowerShell 7，登入 GitHub。[教材庫](https://github.com/robylin829/git-team-practice) · [安裝與登入（第 1–4 節）](https://github.com/robylin829/git-team-practice/blob/main/docs/00-環境準備.md)

在檔案總管開啟解壓縮後、同時看得到 `task-status.txt` 與 `team-plan.md` 的那層資料夾。在網址列輸入 `pwsh` 並按 Enter。

```powershell
git --version
gh auth status
gh auth setup-git
Get-Location
```

## 2. 在 GitHub 建立私有庫

1. 到 GitHub 選 **New repository**。Owner 選自己，名稱可用 `campus-proposal-lab`。
2. 選 **Private**，開啟 **Add README**，建立儲存庫。確認目前分支是 `main`。若帳號以其他名稱初始化，先從儲存庫的 **Branches** 頁將預設分支改名為 `main`。
3. 點 **Code → HTTPS** 並複製網址。下一段會請你貼上這個網址。

## 3. clone 到電腦

這段執行前，`Get-Location` 應顯示解壓縮的教材資料夾。clone 會在隔壁建立新的工作目錄，教材副本仍可當作起始檔來源。

```powershell
$labKit = (Get-Location).Path
$labStarterNames = @('task-status.txt', 'team-plan.md', '.gitignore', '.gitattributes')
$labSources = foreach ($name in $labStarterNames) {
    $source = Join-Path $labKit $name
    if (-not (Test-Path -LiteralPath $source -PathType Leaf)) {
        throw "找不到 $name，請先到解壓縮後的教材根目錄。"
    }
    $source
}
$labRepoUrl = (Read-Host '貼上你剛建立的 GitHub 儲存庫 HTTPS 網址').Trim()
if ($labRepoUrl -notmatch '^https://github\.com/[A-Za-z0-9-]+/[A-Za-z0-9_.-]+/?$') {
    throw '請貼上 Code → HTTPS 顯示的 GitHub 儲存庫網址。'
}
$labFolder = (Read-Host '輸入未使用的本機目錄名稱，例如 campus-proposal-lab').Trim()
if ($labFolder -notmatch '^[a-zA-Z0-9][a-zA-Z0-9_-]*$') {
    throw '請輸入英數字、連字號或底線組成的資料夾名稱。'
}
Set-Location -LiteralPath (Split-Path -Parent $labKit)
if (Test-Path -LiteralPath $labFolder) { throw '目錄已存在，請改用新名稱。' }
git clone "$labRepoUrl" "$labFolder"
if ($LASTEXITCODE -ne 0) { throw 'clone 尚未成功，請讀取上一行的 Git 訊息。' }
Set-Location -LiteralPath $labFolder
git remote -v
git status --short --branch
```

確認 `origin` 是自己的新庫、分支為 `main` 且工作目錄乾淨。若第一段停住，重新打開教材資料夾的 PowerShell，確認網址、登入和新目錄後再跑一次。

## 4. 放入四個起始檔並上傳基準

留在剛剛 clone 的 PowerShell 視窗。需要署名時，使用自己的名字或課堂暱稱，以及 GitHub 設定中顯示的 noreply 信箱。

```powershell
if ((git branch --show-current) -ne 'main') { throw '請先確認你在實作庫的 main 分支。' }
if ((git remote get-url origin).TrimEnd('/') -ne $labRepoUrl.TrimEnd('/')) { throw 'origin 與剛才 clone 的網址不同。' }
foreach ($name in $labStarterNames) {
    if (Test-Path -LiteralPath $name) { throw "已經有 $name，請用 git status 確認目前進度。" }
}
$labGitName = Read-Host '輸入你的 Git 署名'
$labGitEmail = Read-Host '貼上你的 GitHub noreply 信箱'
git config user.name "$labGitName"
git config user.email "$labGitEmail"
Copy-Item -LiteralPath $labSources -Destination . -ErrorAction Stop
git add -- task-status.txt team-plan.md .gitignore .gitattributes
git --no-pager diff --staged --stat
```

確認暫存區只有四個起始檔，再提交並推送。

```powershell
git commit -m '建立校園改善提案的練習基準'
if ($LASTEXITCODE -ne 0) { throw '請先確認基準提交成功。' }
git push -u origin main
if ($LASTEXITCODE -ne 0) { throw '請先處理推送錯誤。' }
Get-Content -LiteralPath task-status.txt
git status --short --branch
gh repo view --web
```

- [ ] GitHub 的 `main` 顯示起始檔，`task-status.txt` 讀到 `todo`。
- [ ] WORKING TREE 乾淨。簡短狀態只顯示分支那一行。
- [ ] 工作分支 `feat/task-status` 和說明檔 `status-guide.txt` 會在正式實作時建立。

若已用舊教材的 `git init` 路線完成同樣的預備成果，可直接開始。開始試教時留在本機練習庫，打開學生講義。[學生講義](https://github.com/robylin829/git-team-practice/blob/main/teaching/student.md)
