# 日日記帳｜Daily Account Book

**版本：v1.0.0**（首個公開部署候選版本）

日式手帳風格的個人記帳 PWA。純前端、無外部 API、無付費素材、無雲端資料庫。

## 版本紀錄
- `v1.0.0`：首個版本，包含離線優先 PWA、IndexedDB 本機帳本、收支管理、存款目標、統計圖表與 JSON／CSV 備份。

## 功能
- 收入／支出新增、修改、刪除
- 日期、項目、類別、金額
- 每月收入、支出與結餘
- 所有紀錄的累積淨結餘估算與存款目標進度條
- 最近 6 個月收入／支出長條圖
- 指定月份收入及支出分類圓餅圖
- 累積結餘趨勢圖
- 關鍵字、類型、類別及日期區間篩選
- JSON 備份還原、CSV 匯入匯出
- IndexedDB 本機資料儲存、Service Worker 離線快取、PWA 安裝

## 本機測試
Service Worker 需要安全來源。請在本機使用 localhost，不要直接以 `file://` 開啟。

若已安裝 Python：

```bash
python -m http.server 8080
```

接著開啟 `http://localhost:8080`。

## 免費部署（GitHub Pages）
1. 建立 GitHub 帳號。
2. 建立一個新的 **Public** repository，例如 `daily-ledger`。
3. 將本資料夾內所有檔案上傳至 repository 根目錄。
4. GitHub Actions 會在每次推送到 `main` 後，自動把網站必要檔案發布到 `gh-pages` 分支。
5. 到 repository 的 **Settings → Pages**。
6. 在 **Build and deployment** 的 Source 選 **Deploy from a branch**。
7. Branch 選 `gh-pages`，資料夾選 `/ (root)`，按 **Save**。
8. GitHub Pages 發布後，網站網址為 `https://ivysu8035-oss.github.io/daily-ledger/`。
9. 先在線上開啟一次，等頁面載入完成及 Service Worker 安裝後，再測試離線。

GitHub Pages 免費方案適用於公開 repository；因此原始程式碼會公開。使用者的記帳內容不會被程式上傳到 GitHub，而是保存在各自瀏覽器的 IndexedDB。GitHub Pages 本身仍會依其政策處理網站存取紀錄。

## GitHub Actions 自動部署
工作流程位於 `.github/workflows/deploy-pages.yml`。每次推送至 `main` 或手動執行工作流程時，會將 `index.html`、PWA manifest、Service Worker 與圖示整理至 `dist/`，並發布到 `gh-pages` 分支。請在 Pages 設定中選取 `gh-pages`／`(root)` 作為發布來源。

## 離線使用
- 首次載入網站需要網路，讓瀏覽器下載程式並安裝 Service Worker。
- 首次成功載入後，靜態程式資源會快取在裝置上；後續可在離線狀態新增、修改、刪除、查詢與分析。
- 資料儲存在該裝置／瀏覽器的 IndexedDB，不會跨裝置自動同步。
- 請定期下載 JSON 備份。清除網站資料、瀏覽器重設、使用無痕模式或更換裝置，都可能造成資料遺失。

## 計算定義
- 月結餘 = 當月收入總額 − 當月支出總額。
- 累積結餘估算 = 所有已記錄收入總額 − 所有已記錄支出總額。
- 達成率 = 累積結餘估算 ÷ 目標金額 × 100%。進度條最多顯示 100%；百分比文字可超過 100%。
- 這是記帳淨結餘估算，不等於銀行實際餘額；未記錄的期初存款、轉帳或其他帳戶不會自動納入。

## 本機資料安全
本專案不送出記帳資料至伺服器，也沒有登入／雲端同步機制。請將 JSON 備份保存在安全位置。瀏覽器是否提供持久儲存空間仍由瀏覽器與作業系統管理，無法保證永不被清除。