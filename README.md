# WICO 雲端居家復健（整合版）

雲端居家復健系統：ESP32 伺服馬達力道控制（輕／重兩段）＋紅外線感測計次，
透過 MQTT（EMQX）與網頁儀表板雙向溝通，訓練紀錄存在瀏覽器並可匯出 CSV。


## 整合改動

| 項目 | 既有版本 | 整合版 |
|---|---|---|
| 頁面結構 | `index.html` + `styles.css` + `app.js` + PWA（manifest / sw / icons） | 單一 `index.html`（CSS/JS 內嵌），不含 PWA |
| 語言 | 英文 | 繁體中文預設，右上角「中 / EN」切換 |
| 裝置識別 | 固定 Device ID，主題 `wico/rehab/<deviceId>/cmd\|status` | 配對碼制，主題 `wico/<配對碼>/cmd\|status`，網頁可產生／輸入配對碼並記住 |
| 數據誠實性 | 開頁即顯示 0，未連裝置也看似有數據 | 真實模式預設：未收到裝置回報前次數顯示「—」、控制鈕停用，逾時（3.5 秒）未回報即回到等待狀態；示範模式須手動切換，紅色橫幅明確標示示範數據且不下發指令 |
| 力道顯示 | 按下即改畫面 | 以裝置回報的 `force` 為準，不先行假設下發成功 |
| 訓練紀錄 | 無 | 完成訓練自動存 `localStorage`（含真實／示範標記），可匯出 CSV、可清除 |
| 韌體 Wi-Fi | 原 repo 內含實際設定值 | 改為佔位符 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`，配對碼 `PAIR_CODE` 佔位符 |

## 使用方式

### 網頁

直接開啟 `index.html`（或部署到 GitHub Pages）。輸入與裝置相同的配對碼後按「連線」，
Broker 固定為 `wss://broker.emqx.io:8084/mqtt`（MQTT over WebSocket，函式庫由 unpkg CDN 載入，需網路）。

- 指令主題：`wico/<配對碼>/cmd`
- 狀態主題：`wico/<配對碼>/status`

沒有裝置時可切換「示範模式」看介面流程；示範產生的紀錄會標記為「示範」，與真實紀錄分開。

### ESP32 韌體

1. Arduino IDE 安裝函式庫：`ESP32Servo`、`PubSubClient`。
2. 開啟 `ESP32_WICO_Rehab/ESP32_WICO_Rehab.ino`，填入自己的 Wi-Fi，並把 `PAIR_CODE`
   改成與網頁相同的配對碼。**不要把真實 Wi-Fi 密碼 commit 到公開 repo。**
3. 接線：伺服馬達訊號 GPIO17、紅外線感測 GPIO27、板載 LED GPIO2。
4. 燒錄後裝置以 `broker.emqx.io:1883` 連 MQTT，訂閱指令主題、每秒回報狀態。

> 注意：公共 EMQX broker 無帳號驗證，配對碼等同通關密語，請用不易猜測的配對碼，
> 不要用預設的 `wico-change-me` 正式上線。

## 檔案

- `index.html` — 單頁儀表板（繁中預設＋中/EN 切換、真實／示範模式、配對碼 MQTT、
  力道下發、IR 計次顯示、訓練紀錄 localStorage＋CSV 匯出）
- `ESP32_WICO_Rehab/ESP32_WICO_Rehab.ino` — ESP32 韌體（配對碼主題版，Wi-Fi 佔位符）
- `README.md` — 本文件

## 驗證狀態（誠實標示）

- ✅ 已用 GitHub connector 讀完原 repo 全部文字檔案（README、index.html、app.js、
  styles.css、manifest、sw.js、icon.svg、ESP32 韌體）後改寫；原 repo 另有
  icon-192.png / icon-512.png 兩張圖示，未納入本單頁整合版。
- ✅ `index.html` 內嵌 JS 已抽出做 `node --check` 語法檢查（結果見交付回報）。
- ⚠️ **未做實機驗證**：本機環境無法直連 EMQX broker，也沒有 ESP32＋伺服馬達＋紅外線
  感測實體裝置；MQTT 連線、力道下發與計次回報需在有裝置與網路的環境實測。
- ⚠️ 韌體未編譯驗證（本機無 Arduino/ESP32 工具鏈）；改動僅限主題字串與佔位符，
  其餘沿用既有版本邏輯。
- ⚠️ 示範模式的計次為前端模擬，僅供介面展示，不代表裝置行為。

## 完整版功能（v2）

- **資料中心**：歷史紀錄統計（總數／近 7 天／平均／最佳／最新／連續天數）、近 14 筆趨勢圖、真實／示範篩選、單筆刪除。
- **匯出／匯入**：CSV、JSON 備份、JSON 匯入合併（自動去重）、列印報告；清除前二次確認。
- **設定**：每日目標與今日進度、大字體、高對比、減少動效，本機持久化。
- **說明**：頁面內使用步驟、連線疑難排解與安全聲明（繁中／EN 同步切換）。
- **錯誤處理**：離線橫幅、全域錯誤攔截提示、歷史資料損壞偵測與備份保留；真實模式與配對碼 MQTT 不變，沒數據不顯示假值。
- 手機版：觸控目標 ≥44px、表格橫向捲動、統計卡自適應欄數。
