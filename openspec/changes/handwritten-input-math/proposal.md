## Why

原本的數學練習系統使用「四選一」的選擇題模式，對於正在學習基礎數學與數字認知的幼兒來說，容易產生盲目點擊（猜測）的情況。透過「手寫輸入」模式，可以強化小朋友對數字字形的記憶，並將數學運算與書寫練習結合，提升學習效果。

## What Changes

- **介面更新**：移除 `options-container` 中的選擇按鈕，替換為一個互動式的手寫畫板（Drawing Pad）。
- **輸入方式**：支援觸控與滑鼠繪圖，並提供「重寫」與「確認」按鈕。
- **後端邏輯**：引入輕量級的幾何識別演算法（$1 Unistroke Recognizer），將手寫軌跡轉換為數字。
- **驗證流程**：修改答案驗證邏輯，改為比對識別出的數字與正確答案。

## Capabilities

### New Capabilities
- `handwritten-recognition`: 核心的手寫數字識別功能，包含 Canvas 繪圖與 $1 識別演算法。
- `math-answer-pad`: 整合在題目下方的輸入控制板，包含畫板與功能按鈕。

### Modified Capabilities
- `game-logic`: 修改題目生成與答案驗證流程，從選擇模式改為輸入模式。

## Impact

- **Affected Files**: `index.html` (此項目為單一 HTML 檔案架構)。
- **User Experience**: 增加了對觸控裝置（如 iPad）的互動性需求。
- **Dependencies**: 無需外部依賴，所有邏輯將以原生 JavaScript 實作。
