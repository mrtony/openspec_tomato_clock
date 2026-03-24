## ADDED Requirements

### Requirement: 提示音播放
系統 SHALL 在計時歸零時播放提示音。

#### Scenario: 工作時間結束播放提示音
- **WHEN** 工作倒數計時歸零
- **THEN** 系統使用 Web Audio API 播放提示音

#### Scenario: 休息時間結束播放提示音
- **WHEN** 休息倒數計時歸零
- **THEN** 系統播放提示音提醒使用者回到工作

### Requirement: 瀏覽器通知
系統 SHALL 在計時歸零時發送瀏覽器通知。

#### Scenario: 工作結束通知
- **WHEN** 工作倒數計時歸零且使用者已授權通知
- **THEN** 系統發送通知「休息一下吧！」

#### Scenario: 請求通知權限
- **WHEN** 使用者首次點擊「開始」按鈕且尚未授權通知
- **THEN** 系統請求瀏覽器通知權限

#### Scenario: 通知未授權時的降級處理
- **WHEN** 計時歸零但使用者未授權通知
- **THEN** 系統仍播放提示音，不發送通知
