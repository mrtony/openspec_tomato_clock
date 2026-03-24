## ADDED Requirements

### Requirement: 超大倒數計時顯示
系統 SHALL 以超大字體顯示倒數計時，格式為「分:秒」（MM:SS）。

#### Scenario: 顯示倒數時間
- **WHEN** 計時器正在運行或已停止
- **THEN** 畫面中央顯示超大字體的倒數時間（如 25:00）

### Requirement: 圓形進度環
系統 SHALL 以 SVG 圓形進度條顯示時間進度。

#### Scenario: 進度環隨時間遞減
- **WHEN** 計時進行中
- **THEN** 圓形進度環從滿圈逐漸減少，反映剩餘時間比例

#### Scenario: 重置時進度環歸滿
- **WHEN** 使用者重置計時器
- **THEN** 圓形進度環回到滿圈狀態

### Requirement: 紅綠主題切換
系統 SHALL 根據工作/休息模式切換介面配色。

#### Scenario: 工作模式紅色主題
- **WHEN** 系統處於工作模式
- **THEN** 進度環、按鈕和強調色使用紅色系配色

#### Scenario: 休息模式綠色主題
- **WHEN** 系統切換到休息模式
- **THEN** 進度環、按鈕和強調色使用綠色系配色，附帶平滑過渡動畫

### Requirement: 控制按鈕
系統 SHALL 提供大而清楚的控制按鈕。

#### Scenario: 顯示開始按鈕
- **WHEN** 計時器未啟動
- **THEN** 顯示「開始」按鈕

#### Scenario: 顯示暫停按鈕
- **WHEN** 計時器正在運行
- **THEN** 顯示「暫停」按鈕

#### Scenario: 重置按鈕始終可見
- **WHEN** 任何狀態下
- **THEN** 「重置」按鈕始終顯示且可點擊

### Requirement: 全螢幕友好設計
系統 SHALL 採用極簡設計，適合全螢幕專注使用。

#### Scenario: 響應式佈局
- **WHEN** 在不同螢幕尺寸的裝置上開啟
- **THEN** 介面自動調整大小，計時數字和按鈕保持清晰可讀

#### Scenario: 深色背景
- **WHEN** 頁面載入
- **THEN** 使用深色背景減少視覺干擾，適合長時間注視
