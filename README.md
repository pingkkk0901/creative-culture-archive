# 拾光・文創系作品典藏

以純 HTML、CSS 與 JavaScript 製作的響應式系網，包含歷屆作品瀏覽、關鍵字搜尋、年度與類別篩選、作品詳細資訊，以及榮譽牆。網站可直接部署為 Render Static Site，無需建置指令或伺服器。

## 本機預覽

直接用瀏覽器開啟 `index.html`，或用任何靜態檔案伺服器提供目前資料夾。

## 更新作品

編輯 `script.js` 最上方的 `WORKS` 陣列。每筆作品包含 `id`、`title`、`author`、`year`、`category`、`image`、`alt`、`description` 和 `tags`。建議將取得授權的圖片放入 `assets/`，並使用相對路徑，例如 `assets/project-name.jpg`。圖片網址及姓名、得獎資料目前均為展示用範例，正式公開前請以已取得授權的正式資料替換。

## 推送至 GitHub

1. 在 GitHub 建立空白 repository。
2. 在此資料夾開啟終端機，執行 `git init`。
3. 執行 `git add .`、`git commit -m "Build creative culture archive site"`。
4. 執行 `git branch -M main`，再執行 `git remote add origin https://github.com/<你的帳號>/<repository 名稱>.git`。
5. 執行 `git push -u origin main`。

## 部署至 Render

此專案已附 `render.yaml` Blueprint。登入 Render，選 **New → Blueprint** 並連接 GitHub repository，即會建立名為 `creative-culture-archive` 的靜態網站；之後推送到 `main` 就會自動重新部署。也可以選 **New → Static Site**，選取 repository，將 Publish Directory 設為 `.`，Build Command 留空。
