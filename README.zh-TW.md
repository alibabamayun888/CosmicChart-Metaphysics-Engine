# CosmicChart｜周易易經傳統文化排盤引擎｜四柱八字·奇門遁甲·七政四餘

**中國傳統術數數位化研究與前端視覺化專案** — 基於 HTML + JavaScript + Layui 建構的靜態 Web 排盤介面，涵蓋四柱八字、奇門遁甲、七政四餘、紫微斗數、大六壬與神煞等傳統文化主題的參數錄入、關係圖展示、趨勢曲線與歷史記錄功能。

**Chinese Metaphysics Chart Engine** — A static web project for traditional Chinese culture research, featuring Bazi, Qimen Dunjia, Qi Zheng Si Yu, relationship visualization, Five Elements trends and chart history.


[简体中文](README.md) | [繁體中文](README.zh-TW.md) | [English](README.en.md) | [專案首頁](https://alibabamayun888.github.io/CosmicChart-Metaphysics-Engine/zh-TW/)

**CosmicChart Metaphysics Engine（天元命盤引擎）**是一個面向中國傳統術數數位化研究的 Web 排盤專案。線上儲存庫目前包含 HTML、JavaScript、Layui 資源及命理排盤頁面，展示手動排盤、八字刑沖關係、七政四餘參數設定、五行運勢曲線與排盤歷史等功能介面。

專案圍繞四柱八字、奇門遁甲、七政四餘、紫微斗數、大六壬和神煞等術數主題組織文件。README 只陳述目前儲存庫或產品截圖能夠確認的內容；若後續發布 Java/Spring Boot、Vue、MySQL 或 API 服務，應同步提交對應原始碼和可執行文件。

## 目錄

- [專案概述](#專案概述)
- [術數模組](#術數模組)
- [目前技術結構](#目前技術結構)
- [核心介面](#核心介面)
- [產品截圖](#產品截圖)
- [儲存庫結構](#儲存庫結構)
- [使用與限制](#使用與限制)
- [資料與隱私](#資料與隱私)
- [常見問題](#常見問題)
- [免責聲明](#免責聲明)
- [授權條款](#授權條款)

## 專案概述

CosmicChart 將傳統命理排盤的輸入、計算結果和視覺化介面轉化為便於研究與擴充的 Web 工程。目前截圖展示出生時間、流年時間、時區、經緯度、農曆設定、星曜選擇、刑沖關係和五行趨勢等互動。

| 能力 | 目前可見內容 |
| --- | --- |
| 排盤參數 | 姓名、性別、出生時間、流年時間、曆法、時區、經緯度 |
| 八字關係 | 年柱、月柱、日柱、時柱、大運和流年等柱位關係 |
| 刑沖分析 | 刑、沖、合、害等關係的圖形化顯示 |
| 七政四餘 | 七政及四餘星曜選擇、地區與時間參數設定 |
| 五行運勢 | 指定時間範圍的趨勢曲線 |
| 歷史記錄 | 儲存、載入和管理排盤記錄的介面 |

## 術數模組

### 四柱八字

圍繞年柱、月柱、日柱、時柱、十神、藏干、大運、流年及刑沖合害關係組織排盤和分析介面。

### 奇門遁甲

儲存庫根目錄包含 [`qimen.html`](qimen.html)。實際排局方法和演算法範圍應以該頁面及其引用程式碼為準。

### 七政四餘

產品截圖展示七政四餘參數頁，可選擇七政、四餘及其他星曜，並設定時間、時區和經緯度。

### 紫微斗數、大六壬與神煞

這些模組出現在現有專案定位與頁面導覽中。若要聲明完整演算法能力，建議補充原始碼入口、範例輸入輸出、測試案例和參考文獻。

### 传统星历与周期研究

项目曾探索将传统星历方法用于时间周期观察。相关内容仅适合文化或学术研究，不构成任何投资或交易建议。

## 目前技術結構

- 靜態 HTML：`qimen.html`、`mail-login.html`
- JavaScript：`js/`
- Layui：`layui/`
- 專案資料：`doc/`
- GitHub Pages 與產品截圖：`docs/`

線上 README 原先描述 Vue3、Spring Boot、Java 17、MySQL、Redis 和 REST API，但目前根目錄未顯示 `frontend/`、`backend/`、`sql/` 或服務端建置檔案，因此不提供無法執行的安裝指令。

## 核心介面

- **手動排盤**：輸入人物、時間、曆法、時區和經緯度資料。
- **刑沖關係圖**：顯示不同柱位間的刑、沖、合、害關係。
- **七政四餘參數**：設定星曜、時間、流年、時區和地理座標。
- **五行運勢與歷史**：顯示趨勢曲線並儲存或載入排盤記錄。

## 產品截圖

### 手動排盤編輯

![CosmicChart 手動八字命盤編輯](docs/assets/Screenshots/001.png)

### 八字刑沖關係圖

![CosmicChart 四柱八字刑沖合害關係](docs/assets/Screenshots/002.png)

### 七政四餘參數設定

![CosmicChart 七政四餘星曜和排盤參數](docs/assets/Screenshots/003.png)

### 五行運勢與排盤歷史

![CosmicChart 五行運勢曲線和命盤歷史](docs/assets/Screenshots/004.png)

## 儲存庫結構

```text
CosmicChart-Metaphysics-Engine/
├── doc/
├── docs/
│   ├── index.html
│   ├── en/index.html
│   ├── zh-TW/index.html
│   └── assets/Screenshots/
├── js/
├── layui/
├── mail-login.html
├── qimen.html
└── README.md
```

## 使用與限制

目前以靜態 Web 檔案為主，建議透過本機 HTTP 服務預覽。發布前應補充支援的瀏覽器、實際入口、演算法資料來源、測試和已知限制；若存在服務端，應提交真實建置檔案、設定範本與資料庫遷移。

## 資料與隱私

姓名、出生日期、出生時間、地理位置與命盤歷史可能構成個人資料。實際部署應僅收集必要資料，說明用途和保存期限，保護傳輸與儲存資料，並提供查詢、更正與刪除方式。

## 常見問題

### CosmicChart 是什麼？

它是中國傳統術數 Web 排盤與視覺化專案，目前可見 HTML、JavaScript、Layui 資源，以及八字、七政四餘和趨勢分析畫面。

### 是否包含完整 Java 後端與 Vue 前端？

目前線上根目錄沒有顯示 `backend/` 或 `frontend/`，因此不能據此宣稱已提供完整服務端。

### 排盤結果可否作為專業決定依據？

不可。術數結果屬傳統文化與娛樂研究，不應替代醫療、法律、財務、投資或心理專業意見。

## 免責聲明

本專案用於傳統文化數位化、軟體開發和學術交流。排盤、運勢、星曆或數位資產週期內容僅供文化探索與娛樂參考，不構成任何專業或投資建議，也不保證準確性或結果。

## 授權條款

目前線上儲存庫根目錄未顯示標準 `LICENSE` 檔案，因此不聲明 MIT 或其他授權。程式碼所有者應在發布前加入真實適用的完整授權條款。

## 聯絡與支援

| 管道 | 地址 |
| --- | --- |
| Email | <ttpoker40@gmail.com> |
| Telegram | [@alibabama401](https://t.me/alibabama401) |
| Issues | [CosmicChart GitHub Issues](https://github.com/alibabamayun888/CosmicChart-Metaphysics-Engine/issues) |
