# 神不吃甜點 Bar｜GitHub Pages 部署版

這份檔案是可直接上線的完整網站，包含像素場景、遊戲、48 張散文小卡、貓咪名冊、書封、蛋糕 favicon，以及新版書訊的 9 個購書連結。檔案已建置好，不必安裝套件或執行建置指令。

## 用 GitHub 網頁部署

1. 建立一個公開儲存庫，例如 `nosweettooth-bar`。如果是空的儲存庫，可從首頁點 **uploading an existing file**；如果已有檔案，點 **Add file → Upload files**。
2. 解壓縮 ZIP，將裡面的 `index.html`、整個 `assets/` 資料夾和其他檔案一起上傳到儲存庫的最上層，再提交。請保留原有的資料夾結構。壓縮包已包含空白的 `.nojekyll`；Mac 的 Finder 可按 **⌘⇧.** 顯示它。若 GitHub 上傳畫面沒有列出它，也可以在儲存庫根目錄用 **Add file → Create new file** 新增同名空白檔。
3. 到 **Settings → Pages**，在 **Source** 選 **Deploy from a branch**，在 **Branch** 選 `main` 和 `/(root)`，按 **Save**。等部署完成後，從同一頁點 **Visit site**。

網站網址通常為 `https://你的帳號.github.io/nosweettooth-bar/`（將儲存庫名稱換成你的實際名稱）。

[GitHub Pages 官方設定說明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 本機預覽與遊戲進度

若想先在電腦上預覽，可在解壓縮後的目錄執行 `python3 -m http.server 8000`，再開啟 `http://localhost:8000/`。啟動遊戲需要透過 HTTP 載入場景素材，直接雙擊 HTML 可能無法載入。

進度存在訪客的瀏覽器。舊網址與 GitHub Pages 網址分開儲存，舊站的收集紀錄不會自動帶到新網址。
