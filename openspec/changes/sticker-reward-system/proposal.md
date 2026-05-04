## Why

為了提升小朋友練習數學的動力與成就感，我們需要一個長期的激勵機制。目前的遊戲在打敗魔王後雖然有慶祝，但缺乏持久的累積感。透過「貼紙搜集系統」，小朋友可以將每次努力的成果轉化為實體的「蒐藏」，建立長期的遊戲目標。

## What Changes

- 新增「貼紙書」功能，用於存放與查看已獲得的貼紙。
- 在左側進度條下方新增「貼紙書」入口按鈕。
- 修改魔王戰勝利邏輯，確保每次擊敗魔王後都能獲得一張隨機貼紙。
- 整合 `localStorage` 實現跨工作階段的貼紙存檔功能。

## Capabilities

### New Capabilities
- `sticker-collection`: 負責管理貼紙的獲取、解鎖狀態與資料持久化（localStorage）。
- `sticker-book-ui`: 提供展示已搜集與未解鎖貼紙的互動式介面（Modal）。
- `reward-engine`: 實作擊敗魔王後的隨機貼紙派發邏輯。

### Modified Capabilities
- `game-logic`: 修改完成挑戰後的流程，串接獎勵引擎派發貼紙。

## Impact

- `index.html`: 新增貼紙書介面、按鈕樣式及相關 JavaScript 邏輯。
- 瀏覽器儲存：使用 `localStorage` 儲存解鎖的貼紙 ID 陣列。
