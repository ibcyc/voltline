# Voltline

Voltline 是一個把任務變成電池的工作站。任務充電後可用輸送帶、夾子與其他零件組合成脈波方塊。

## 本機開發

在 Repository 根目錄執行 `python3 -m http.server 8000 --bind 127.0.0.1`，再開啟 <http://127.0.0.1:8000/>。網站由 `index.html` 和 `js/` 組成，直接由靜態伺服器提供。

## 發佈

在 GitHub 的 **Settings → Pages** 將 **Source** 設成 **GitHub Actions**。推送至 `main` 或手動執行 **Publish GitHub Pages** 會發佈 `index.html` 和 `js/`。在 Pages 設定中可綁定 `voltline.ibcyc.com` 並啟用 **Enforce HTTPS**。

## 從舊網址搬移存檔

1. 用原本有存檔的瀏覽器和使用者設定檔開啟 [舊版 Voltline](https://ibcyc.com/studio/voltline/)。
2. 開啟左下角選單，選 **資料 → 下載 .json**。保留下載的備份。
3. 在新網站開啟 **資料 → 從檔案匯入**，選擇剛下載的檔案。匯入會立即套用整份存檔，若新網站已有進度，先把新站存檔另行備份。
4. 核對工作站、任務、成就與設定，重新整理一次，確認存檔仍在。工具列上次展開的分類需在新站重新選一次。

舊網站若仍有第一版待辦，現有程式會在啟動時先把待辦讀成任務，再由相同的資料面板匯出。
