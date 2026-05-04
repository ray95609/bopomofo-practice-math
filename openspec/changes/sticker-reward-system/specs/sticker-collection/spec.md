## ADDED Requirements

### Requirement: 貼紙資料儲存 (Sticker Storage)
系統必須能夠在本地瀏覽器儲存小公主已獲得的貼紙 ID 列表。

#### Scenario: 首次進入遊戲
- **WHEN** 小公主第一次打開練習本
- **THEN** 系統應初始化一個空的貼紙清單並儲存於 localStorage

#### Scenario: 儲存新獲得的貼紙
- **WHEN** 小公主獲得新貼紙
- **THEN** 系統應將貼紙 ID 加入列表並更新 localStorage

### Requirement: 隨機獎勵發放 (Random Reward Granting)
每次擊敗魔王後，系統必須從尚未搜集的貼紙庫中隨機挑選一張發放。

#### Scenario: 擊敗魔王獲得貼紙
- **WHEN** 遊戲狀態轉為魔王被擊敗
- **THEN** 系統隨機選出一張未擁有的貼紙，並將其標記為已搜集

#### Scenario: 貼紙已全數搜集
- **WHEN** 小公主已擁有所有貼紙且擊敗魔王
- **THEN** 系統發放「全搜集紀念金幣」作為特別獎勵
