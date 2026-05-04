## Context

目前的 `index.html` 是一個獨立的 Web 應用，包含 HTML, CSS 與 JavaScript。遊戲核心邏輯在 `<script>` 標籤內，使用多個全域變數管理狀態。目前的輸入方式是 `renderOptions()` 產生的 4 個按鈕，點擊後觸控 `checkAnswer()`。

## Goals / Non-Goals

**Goals:**
- 提供一個流暢的 Canvas 手寫區域。
- 整合 $1 Unistroke Recognizer 演算法進行 0-9 數字識別。
- 保持單一檔案架構，不增加外部 HTTP 請求（JS 演算法直接內嵌）。
- 支援行動裝置觸控。

**Non-Goals:**
- 識別多位數（目前題目答案均為 1-10，10 可視為例外處理或引導寫 1 與 0）。
- 識別運算符號（如 +, -）。
- 建立雲端識別 API。

## Decisions

### 1. 使用 $1 Unistroke Recognizer
- **Rationale**: 相比 TensorFlow.js (MNIST)，$1 Recognizer 非常輕量（約 100 行代碼），適合內嵌在單一 HTML 中。它對單筆劃的數字（如 1, 2, 3, 7, 0）識別效果極佳。
- **Alternatives**: 
  - TensorFlow.js: 太大且需要載入模型檔案。
  - MyScript iink: 需要 API Key 且依賴網路。

### 2. Canvas 繪圖實作
- **Rationale**: 使用原生 Canvas API 處理 `pointerdown`, `pointermove`, `pointerup`，這樣可以同時支援滑鼠與觸控筆/手指。
- **Styling**: 畫筆設定為圓頭 (`lineCap = 'round'`)，顏色使用主題粉色，並加入簡單的陰影效果。

### 3. 識別流程與驗證
- **Rationale**: 為了降低錯誤率，識別將在點擊「確認」按鈕後觸發。系統會將畫板上的座標點陣列傳給 `$1.recognize()`，取最高分的結果。

## Risks / Trade-offs

- **[Risk] 數字 10 的識別** → **Mitigation**: 由於 $1 是「單筆劃」識別器，寫 10 需要兩筆。我們可以：(1) 引導小朋友寫大一點的 0 或 1；(2) 在演算法中加入多筆劃支援（$N Recognizer）或特殊處理。針對幼兒，目前計畫先優化 0-9，10 則考慮特殊顯示或放寬判定。
- **[Risk] 手寫筆跡過於潦草** → **Mitigation**: 在識別後、確認前，先在畫板角落或算式中顯示預覽，讓小朋友知道系統讀到了什麼。
