## ADDED Requirements

### Requirement: 手寫軌跡捕捉
系統必須能捕捉使用者在 Canvas 上的觸控或滑鼠軌跡點，並存儲為座標陣列供識別引擎使用。

#### Scenario: 使用者開始繪圖
- **WHEN** 使用者在 Canvas 上進行 `pointerdown` 並移動時
- **THEN** 系統必須即時在畫面上繪製線條，並記錄每個點的 (x, y) 座標

### Requirement: 數字識別演算法
系統必須整合 $1 Unistroke Recognizer 演算法，能對捕捉到的單筆劃軌跡進行分析，並回傳最匹配的數字（0-9）。

#### Scenario: 識別手寫數字 3
- **WHEN** 使用者畫出一個類似「3」的筆劃並觸發識別時
- **THEN** 系統回傳的識別結果必須包含數字「3」且信心分數最高

### Requirement: 預設模板庫
系統必須內建一套針對 0-9 數字的標準手寫模板，確保基礎識別的準確度。

#### Scenario: 初始化模板
- **WHEN** 遊戲啟動時
- **THEN** 識別引擎必須載入內嵌的 0-9 數字模板資料
