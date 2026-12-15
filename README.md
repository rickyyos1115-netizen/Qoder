# 貪食蛇・本機經典版 (Local Classic Snake)

這是一個採用純前端技術（HTML5 Canvas、CSS3、原生 JavaScript）開發的經典貪食蛇網頁小遊戲，整合為單一檔案，無需架設後端伺服器即可直接在瀏覽器執行，並透過瀏覽器內建的 `localStorage` 實現完整的本機資料持久化儲存。

## ✨ 專案特色

* **零依賴單一檔案**：所有結構、樣式與邏輯皆封裝於 `index.html`，雙擊即可離線遊玩。
* **本機資料持久化 (`localStorage`)**：
  * **玩家檔案系統**：首次遊玩可設定專屬暱稱（支援隨時更改），資料自動保存於本機。
  * **本地前 5 名排行榜**：自動記錄每局「玩家暱稱、分數、遊玩時間」，並依分數高低排序顯示（最多保留 200 筆歷史紀錄）。
  * **遊戲設定自動記憶**：調整「移動速度（慢 / 中 / 快）」與「穿牆模式」後自動儲存，下次開啟自動套用。
  * **安全資料管理**：提供「清除本地紀錄」功能與二次確認彈窗，可隨時重置所有本機資料。
* **多裝置操控支援**：
  * **電腦端**：支援方向鍵（`↑` `↓` `←` `→`）與 `W` `A` `S` `D` 轉向、`Space` 暫停/繼續、`Enter` 快速重新開始，並具備轉向指令佇列防止連按誤判自撞。
  * **行動端**：提供觸控虛擬方向鍵（D-Pad）以及棋盤滑動手勢操作。
* **現代暗黑介面設計**：採用深色主題搭配高解析度 Retina/HiDPI 畫布渲染、漸層蛇身與發光果實動畫。

## 🚀 快速開始

### 方法一：直接開啟（推薦）
1. 下載專案中的 `index.html` 檔案。
2. 直接使用任意現代瀏覽器（Chrome、Edge、Firefox、Safari）雙擊開啟 `index.html` 即可開始遊玩。

### 方法二：使用 Python 啟動本機伺服器（選用）
若希望透過 HTTP 協定在區網或本機測試，可使用 Python 內建模組啟動伺服器：

```bash
# 在專案根目錄執行
python -m http.server 8000
```
接著在瀏覽器網址列輸入 `http://localhost:8000` 即可遊玩。

## 💾 本機儲存資料結構說明

本專案透過 `localStorage` 管理以下三個鍵值（Keys），若瀏覽器處於無痕模式或封鎖儲存權限，遊戲仍可正常運行（資料僅保留於當次分頁記憶體）：

| 鍵值名稱 (`Key`) | 資料格式 | 說明 |
| :--- | :--- | :--- |
| `snakeGame.local.profile.v1` | JSON Object | 儲存玩家暱稱與最後更新時間 (`name`, `updatedAt`) |
| `snakeGame.local.scores.v1` | JSON Array | 儲存歷史對戰紀錄陣列 (`id`, `name`, `score`, `date`) |
| `snakeGame.local.settings.v1` | JSON Object | 儲存速度等級與穿牆開關狀態 (`speed`, `wrap`) |

## 🛠️ 技術棧

* **HTML5**（語意化標籤與 Canvas 2D 繪圖）
* **CSS3**（CSS Variables、Grid / Flexbox 響應式佈局、玻璃擬態與動畫）
* **Vanilla JavaScript (ES6+)**（`requestAnimationFrame` 遊戲主迴圈、`localStorage` 狀態管理、Pointer Events 觸控手勢）