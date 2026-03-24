## ADDED Requirements

### Requirement: 自訂工作時間
系統 SHALL 允許使用者自訂工作時段的時間長度。

#### Scenario: 修改工作時間
- **WHEN** 使用者將工作時間設定為 30 分鐘
- **THEN** 下次工作時段使用 30 分鐘作為倒數起始值

#### Scenario: 計時中不可修改
- **WHEN** 計時器正在運行時
- **THEN** 時間設定欄位為禁用狀態，無法修改

### Requirement: 自訂休息時間
系統 SHALL 允許使用者自訂短休息和長休息的時間長度。

#### Scenario: 修改短休息時間
- **WHEN** 使用者將短休息時間設定為 10 分鐘
- **THEN** 下次短休息使用 10 分鐘

#### Scenario: 修改長休息時間
- **WHEN** 使用者將長休息時間設定為 20 分鐘
- **THEN** 下次長休息使用 20 分鐘
