## Context

全新專案，目前無任何既有程式碼。需建立一個番茄鐘計時器網頁應用，使用純 HTML + CSS + JavaScript，無外部依賴。目標是極簡、全螢幕友好的單頁應用。

## Goals / Non-Goals

**Goals:**
- 建立可直接在瀏覽器開啟的單一 `index.html` 檔案
- 精確的倒數計時（避免 `setInterval` 漂移問題）
- 流暢的圓形進度環動畫
- 工作/休息模式的視覺主題即時切換
- 響應式設計，適合桌面與行動裝置全螢幕使用

**Non-Goals:**
- 不做後端或資料持久化（不使用 localStorage）
- 不做多使用者或帳號系統
- 不做 PWA 離線支援
- 不做歷史紀錄跨日保存

## Decisions

### 1. 單一 HTML 檔案架構
**選擇**：所有 CSS 和 JavaScript 內嵌於 `index.html`
**理由**：零部署成本，雙擊即可使用，無需建置工具或伺服器
**替代方案**：分離 CSS/JS 檔案 — 增加複雜度但無明顯好處

### 2. 使用 `performance.now()` 計時而非純 `setInterval`
**選擇**：以 `setInterval` 驅動 UI 更新，但實際剩餘時間由 `Date.now()` 計算
**理由**：`setInterval` 在背景分頁時會被瀏覽器節流，純計數器會漂移。用絕對時間戳差值確保精準
**替代方案**：`requestAnimationFrame` — 背景分頁時完全暫停，不適合計時器

### 3. SVG 圓形進度環
**選擇**：使用 SVG `<circle>` 搭配 `stroke-dasharray` / `stroke-dashoffset` 實現
**理由**：純 CSS 實現簡潔、效能好、易於控制動畫，不需 Canvas
**替代方案**：Canvas 繪製 — 過於複雜；CSS conic-gradient — 瀏覽器相容性較差

### 4. Web Audio API 產生提示音
**選擇**：使用 `AudioContext` 和 `OscillatorNode` 程式化產生提示音
**理由**：無需載入外部音檔，零依賴
**替代方案**：嵌入 base64 音檔 — 增加檔案大小

### 5. CSS 自訂屬性實現主題切換
**選擇**：透過 CSS custom properties（`--primary-color` 等）切換紅/綠主題
**理由**：只需更換 `<body>` 的 class 即可整體切換配色，簡潔高效

### 6. 設定功能使用 HTML `<input type="number">`
**選擇**：直接在頁面上顯示可編輯的時間設定欄位
**理由**：避免額外的設定彈窗或頁面，保持極簡

## Risks / Trade-offs

- **[瀏覽器通知需要使用者授權]** → 首次使用時主動請求 `Notification.requestPermission()`，授權失敗時仍播放提示音
- **[背景分頁 setInterval 節流]** → 使用絕對時間戳計算剩餘秒數，確保切回時顯示正確時間
- **[行動裝置螢幕鎖定]** → 不在本次範圍內處理，但計時邏輯基於時間戳，回到頁面時會自動修正
- **[Web Audio API 需要使用者互動]** → 在使用者首次點擊按鈕時初始化 AudioContext
