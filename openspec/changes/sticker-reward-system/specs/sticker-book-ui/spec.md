## ADDED Requirements

### Requirement: 貼紙書入口 (Sticker Book Entry)
在側邊欄（進度條下方）必須提供一個顯眼的貼紙書入口按鈕。

#### Scenario: 查看貼紙書
- **WHEN** 點擊側邊欄的貼紙書按鈕
- **THEN** 系統彈出貼紙書展示視窗

### Requirement: 貼紙展示介面 (Sticker Display UI)
貼紙書視窗必須以格狀佈局展示所有可能的貼紙，並區分「已獲得」與「未獲得」狀態。

#### Scenario: 展示貼紙狀態
- **WHEN** 打開貼紙書
- **THEN** 已獲得的貼紙顯示其對應 Emoji，未獲得的顯示為灰色鎖頭
