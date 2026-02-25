# ONE桌遊打掃人員管理系統

> 🧹 24小時自助麻將館專用打掃管理系統  
> LINE Bot + Google Apps Script + Google Sheets  
> 零成本部署，30-50分鐘完成設定

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-LINE%20Bot-00C300)](https://line.me/)
[![Backend](https://img.shields.io/badge/Backend-Google%20Apps%20Script-4285F4)](https://script.google.com/)

---

## 📖 目錄

- [系統簡介](#系統簡介)
- [功能特色](#功能特色)
- [快速開始](#快速開始)
- [文件結構](#文件結構)
- [部署步驟](#部署步驟)
- [常見問題](#常見問題)
- [更新日誌](#更新日誌)
- [授權條款](#授權條款)

---

## 系統簡介

**ONE桌遊打掃人員管理系統**是專為 24 小時自助麻將館設計的打掃管理解決方案。

### 🎯 核心功能

- ✅ **LINE Bot 打卡**：早班/晚班一鍵打卡
- ✅ **GPS 定位檢查**：不在範圍內可打卡，標記異常
- ✅ **異常自動通知**：即時通知總店長 + 店長
- ✅ **週期任務管理**：每週/每月任務自動提醒
- ✅ **故障回報**：影片上傳 + 即時通知
- ✅ **遺留物品管理**：拍照回報 + 狀態追蹤
- ✅ **特別問題回報**：故意灑牌、超級亂、抽菸等
- ✅ **薪資自動計算**：缺勤自動扣款 + Excel 匯出
- ✅ **店長管理介面**：Web 介面監控本店
- ✅ **總店長監控**：90 家店總覽 + 異常中心

### 💰 成本優勢

- **零月費**：使用 Google Apps Script（免費額度充足）
- **零硬體成本**：純雲端解決方案
- **零學習成本**：LINE Bot 操作，打掃人員立即上手

### 📊 適用規模

- 店家數量：1 - 無限家店
- 人員數量：每店 1-10 人
- 總人員數：已驗證可支援 2,700 人

---

## 功能特色

### 👤 打掃人員端（LINE Bot）

```
┌─────────────────────────┐
│   🧹 ONE桌遊清潔系統    │
├─────────────────────────┤
│ 🕐 早班打卡             │
│ 🕑 晚班打卡             │
│ 📋 本月出勤記錄         │
│ 📦 遺留物品回報         │
│ ⚠️ 故障回報             │
│ 🚨 特別問題回報         │
└─────────────────────────┘
```

**打卡流程：**
1. 點擊「早班打卡」或「晚班打卡」
2. 選擇打掃區域（包廂、公共區域、廁所）
3. 系統自動記錄時間 + GPS 位置
4. 即時收到確認訊息

### 🏪 店長端（Web 管理介面）

**7 大功能模組：**
- 📊 今日出勤：即時查看打卡狀況
- 👥 人員名單：新增/編輯打掃人員
- 📋 任務紀錄：查詢歷史打卡記錄
- ⚠️ 故障回報：查看影片 + 標記處理狀態
- 📦 遺留物品：查看照片 + 聯繫客人
- 📸 特別任務：指派需拍照的特殊清潔任務
- 💰 薪資計算：自動計算 + 匯出 Excel

### 🏢 總店長端（總部監控）

**4 大核心功能：**
- 📊 全店總覽：90 家店出勤狀況一目了然
- ⚠️ 異常通知中心：即時掌握所有異常
- 📌 指派問題管理：總店長指派特別問題（如：某桌麻將牌壞掉）
- 💰 全店薪資：總薪資統計 + 批量匯出

---

## 快速開始

### 📋 前置需求

1. **Google 帳號**（用於 Google Sheets + Apps Script）
2. **LINE 帳號**（用於建立 LINE Bot）
3. **30-50 分鐘時間**（完成部署）

### ⚡ 快速部署（6 個階段）

| 階段 | 時間 | 說明 |
|------|------|------|
| 1️⃣ 建立 Google Sheets | 10分鐘 | 建立 10 張資料表 |
| 2️⃣ 建立 LINE Bot | 10分鐘 | 取得 Token |
| 3️⃣ 部署 Apps Script | 15分鐘 | 後端程式碼 |
| 4️⃣ 測試 LINE Bot | 5分鐘 | 打卡測試 |
| 5️⃣ 部署管理介面 | 5分鐘 | 店長/總店長介面 |
| 6️⃣ 新增員工測試 | 5分鐘 | 正式上線 |

**詳細步驟請參考：** [05_完整部署指南.txt](./05_完整部署指南.txt)

---

## 文件結構

```
one-cleaning-system/
├── README.md                           # 本文件
├── 00_打掃工作內容總表.txt            # 完整工作清單（給打掃人員）
├── 01_資料表結構.txt                  # Google Sheets 10張表結構
├── 02_GAS後端程式碼.txt               # Google Apps Script 完整程式碼
├── 03_店長管理介面.txt                # 店長 Web 介面 HTML
├── 04_總店長管理介面.txt              # 總店長 Web 介面 HTML
└── 05_完整部署指南.txt                # 詳細部署步驟（含常見問題）
```

### 📄 文件說明

#### 00_打掃工作內容總表.txt
- 完整工作內容說明
- 考勤規則、週期任務、回報流程
- 薪資計算方式
- 異常通知規則
- **用途：** 給打掃人員看的工作手冊

#### 01_資料表結構.txt
- 10 張 Google Sheets 工作表定義
- 每個欄位的詳細說明
- 範例資料
- **用途：** 建立資料庫時參考

#### 02_GAS後端程式碼.txt
- Google Apps Script 完整程式碼
- LINE Bot Webhook 接收器
- 打卡邏輯、GPS 檢查、異常通知
- 定時觸發器（每日檢查）
- **用途：** 複製到 Apps Script 編輯器

#### 03_店長管理介面.txt
- HTML + JavaScript 完整程式碼
- 7 個功能模組
- **用途：** 部署為店長 Web 介面

#### 04_總店長管理介面.txt
- HTML + JavaScript 完整程式碼
- 4 個核心功能 + 系統設定
- **用途：** 部署為總店長監控介面

#### 05_完整部署指南.txt
- 詳細的 6 階段部署步驟
- 每個步驟都有打勾清單
- 常見問題排除
- 進階功能建議
- **用途：** 部署時的操作手冊

---

## 部署步驟

### 📝 開始前準備

1. ⭐ **Star 本專案**（可選）
2. 📥 **Clone 或下載本專案**
   ```bash
   git clone https://github.com/ken0900101318-beep/one-cleaning-system.git
   ```
3. 📖 **開啟 `05_完整部署指南.txt`**

### 🚀 部署流程

#### 階段一：建立 Google Sheets（10分鐘）

1. 建立新的 Google 試算表
2. 依照 `01_資料表結構.txt` 建立 10 個工作表
3. 填入基礎資料（店家資料、系統設定）
4. 複製試算表 ID

#### 階段二：建立 LINE Bot（10分鐘）

1. 登入 [LINE Developers Console](https://developers.line.biz/)
2. 建立 Messaging API Channel
3. 取得 **Channel Secret**
4. 取得 **Channel Access Token**

#### 階段三：部署 Apps Script（15分鐘）

1. 開啟 Google Sheets → 擴充功能 → Apps Script
2. 複製 `02_GAS後端程式碼.txt` 內容
3. 修改 CONFIG 區塊（填入 3 個值）
4. 部署為 Web 應用程式
5. 設定 LINE Bot Webhook URL
6. 建立定時觸發器

#### 階段四：測試 LINE Bot（5分鐘）

1. 加入 Bot 好友
2. 取得 LINE User ID
3. 填入人員資料表
4. 測試打卡功能

#### 階段五：部署管理介面（5分鐘）

1. 新增 HTML 檔案（店長介面 + 總店長介面）
2. 新增 `doGet` 函式
3. 重新部署
4. 測試介面訪問

#### 階段六：新增員工測試（5分鐘）

1. 新增實際打掃人員
2. 通知打掃人員使用方式
3. 設定店長權限
4. 總店長監控測試

**詳細步驟請參考：** [05_完整部署指南.txt](./05_完整部署指南.txt)

---

## 常見問題

### Q1: LINE Bot 沒有回應？

**檢查清單：**
- [ ] Webhook URL 是否正確
- [ ] Webhook 是否啟用（Enabled）
- [ ] Apps Script 是否部署為「任何人」可存取
- [ ] Channel Access Token 是否正確

### Q2: 打卡後沒有記錄？

**檢查清單：**
- [ ] 試算表 ID 是否正確
- [ ] 人員資料中的 LINE ID 是否正確
- [ ] Apps Script 執行記錄是否有錯誤

### Q3: GPS 檢查不準確？

**解決方式：**
- 調整店家資料中的「GPS範圍」（預設 50m，可調大至 100-200m）
- 確認「GPS中心點」座標正確

### Q4: 介面無法開啟？

**檢查清單：**
- [ ] 是否重新部署（新增 doGet 函式後需重新部署）
- [ ] 網址是否正確（需包含 `?page=store` 或 `?page=admin`）

### Q5: 如何取得 GPS 座標？

**步驟：**
1. 在 Google Maps 上找到店家位置
2. 右鍵點擊該位置
3. 第一行數字就是座標（緯度,經度）

### Q6: 影片上傳失敗？

**檢查：**
- 影片大小是否超過 50MB
- LINE 是否支援該影片格式
- 建議使用手機直接拍攝上傳

更多問題請參考：[05_完整部署指南.txt](./05_完整部署指南.txt) 的「常見問題排除」章節

---

## 系統架構

```
打掃人員（LINE Bot）
        ↓
   LINE Webhook
        ↓
Google Apps Script（後端邏輯）
        ↓
Google Sheets（資料庫）
        ↑
  Web 介面（店長/總店長）
```

### 技術棧

- **前端（打掃人員）：** LINE Messaging API
- **前端（管理）：** HTML + JavaScript
- **後端：** Google Apps Script
- **資料庫：** Google Sheets
- **通知：** LINE Push Message

---

## 進階功能（選做）

系統已包含基礎功能，以下為可擴展的進階功能：

### 📸 影片/照片自動上傳

- 整合 Google Drive API
- 自動建立資料夾儲存媒體檔案
- 照片自動壓縮

### 🔔 更多通知管道

- Email 通知
- SMS 簡訊通知
- Telegram Bot

### 📊 進階報表

- 出勤率趨勢分析
- 異常分布統計
- 薪資成本分析

### 🤖 AI 功能

- 照片品質自動檢查（AI 判斷清潔品質）
- 異常預測（預測哪些人員可能缺勤）

---

## 更新日誌

### v1.0.0 (2026-02-26)

**初版功能：**
- ✅ LINE Bot 打卡系統
- ✅ GPS 定位檢查
- ✅ 異常自動通知
- ✅ 週期任務管理
- ✅ 故障回報
- ✅ 遺留物品管理
- ✅ 特別問題回報
- ✅ 薪資自動計算
- ✅ 店長管理介面
- ✅ 總店長監控介面

---

## 授權條款

本專案採用 **MIT License**。

```
MIT License

Copyright (c) 2026 ONE桌遊

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 支援與回饋

### 📞 聯絡方式

- **GitHub Issues：** [提交問題](https://github.com/ken0900101318-beep/one-cleaning-system/issues)
- **Telegram：** @dylan0840

### 🌟 貢獻

歡迎提交 Pull Request 或 Issue！

如果本專案對您有幫助，請給我們一個 ⭐ Star！

---

## 相關專案

- [ONE桌遊用戶端功能說明](https://github.com/ken0900101318-beep/one-user-manual)
- [ONE桌遊商家端教育訓練](https://github.com/ken0900101318-beep/one-merchant-training)
- [ONE桌遊 AI 客服系統](https://github.com/ken0900101318-beep/ai-customer-service-demo)
- [ONE桌遊總部戰情室](https://github.com/ken0900101318-beep/one-hq-dashboard)

---

**© 2026 ONE桌遊 | 版權所有**

**快速開始：** 📖 [05_完整部署指南.txt](./05_完整部署指南.txt)
