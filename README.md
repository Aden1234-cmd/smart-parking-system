# 智慧停車場管理系統（期末專題）

## 專題介紹
本專題使用 HTML、CSS 與 JavaScript 製作智慧停車場網頁模擬系統，透過 Webcam 擷取影像，再使用 Tesseract.js OCR 讀取影像中的英數文字作為車牌辨識示範，並模擬車輛進出場、柵欄及停車費用計算。

## 功能
1. Webcam 啟動、關閉及拍照辨識。
2. 可手動修正辨識結果，也可隨機產生測試車牌。
3. 防止同一車牌重複進場。
4. 停車位上限 20 台，額滿時阻擋新車進場。
5. 車輛進場時記錄車牌及進場時間。
6. 防止沒有進場紀錄的車輛出場。
7. 出場時計算停車時間與費用。
8. 顯示停車紀錄、剩餘車位及累計收入。
9. 使用 localStorage 保存瀏覽器中的測試資料。

## 使用技術
- HTML5
- CSS3（含 RWD）
- JavaScript
- Webcam API（getUserMedia）
- Tesseract.js 5（OCR 文字辨識）
- localStorage

## 如何執行
1. 將整個資料夾解壓縮。
2. 使用 Visual Studio Code 開啟資料夾。
3. 使用 Live Server 開啟 `index.html`，或透過 localhost 網址瀏覽。
4. 按「開啟 Webcam」，並允許瀏覽器使用攝影機。
5. 將車牌放在鏡頭前，按「拍照並辨識車牌」。辨識結果可手動修改。
6. 按「車輛進場」測試入場；輸入相同車牌再次進場可測試重複阻擋。
7. 使用同一車牌按「車輛出場」測試結算。

## Demo 建議測試順序
1. 展示首頁、目前停車數量、剩餘車位及累計收入。
2. 開啟 Webcam，展示即時影像。
3. 拍攝車牌並展示 OCR 辨識結果（也可用手動輸入或隨機車牌示範）。
4. 讓一台車進場，展示柵欄動畫、入場時間及剩餘車位更新。
5. 用相同車牌再次進場，展示重複進場阻擋。
6. 展示出場計費，說明每 30 分鐘 20 元，不足 30 分鐘以一個計費單位計算。
7. 展示出場紀錄、累計收入及車位釋出。
8. 說明滿位時會阻擋新車進場；可在程式中以 20 台測試資料展示。

## 專題限制與說明
- Tesseract.js 是通用 OCR 文字辨識工具，不是專門訓練的車牌辨識 AI 模型；辨識結果會受光線、角度及影像清晰度影響，Demo 時應確認或手動修正車牌。
- 柵欄是網頁動畫模擬，沒有連接實體柵欄馬達。
- 停車資料保存在目前瀏覽器的 localStorage，不是雲端或多人共用資料庫。
- Webcam 通常需要在 localhost 或 HTTPS 環境下執行，並允許瀏覽器使用攝影機。

## GitHub 上傳
在 GitHub 建立新的 Public repository（例如 `smart-parking-system`），將本資料夾內的 `index.html`、`README.md` 上傳至 repository 根目錄。上傳完成後，repository 網址即可作為期末表單的「作品 GitHub 連結」。

若要提供可直接操作的線上 Demo，可在 repository 的 Settings → Pages → Build and deployment 選擇 Deploy from a branch，Branch 選 `main`、資料夾選 `/(root)` 後儲存。部署完成後，GitHub Pages 會提供網站網址。使用 Webcam 時仍須允許瀏覽器權限。
