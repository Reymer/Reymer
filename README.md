# 嗨，我是 Extra 👋

[English](https://github.com/Extra) | **中文**

---

## 我的產品

### [CityShield](https://cityshield.extarvision.com/) — 災害應變演練平台

**消防演練，直接在真實街區上進行。** 給一個地址，CityShield 用國土測繪中心的建物、數值地形、道路與台水消防栓圖資，建出那一塊街區的 3D 場景。教官在上面排情境，隊員多人連線演練。

[![CityShield](https://cityshield.extarvision.com/images/og-preview.jpg)](https://cityshield.extarvision.com/)

- **真實街區 3D 場景** — 從公開圖資取回地形、建物、道路與水系，消防栓、號誌與電線桿都擺在真實位置
- **AI 生成情境腳本** — 地址、現場照片、影片或新聞報導 → 情境初稿，照 SOP 排任務與出動編組，可逐項修改
- **多人連線演練** — 開房或加入房間，空著的席位由 AI 隊員照 SOP 補上，也能用上帝視角看全場
- **演練結束立即講評** — 依身分計分、標記逾期，事件時間軸精確到秒；可自由運鏡或鎖定任一隊員視角回放
- **火災模擬** — 以美國 NIST 的 CFAST 區域火災模型，整棟逐間計算延燒與煙層
- **無人機即時同步** — DJI 無人機的遙測與 720p／30 fps 影像即時帶進 3D 街區，每趟飛行都錄下來可回放

**災害類型：** 火災、水災、地震、化學災害、建築倒塌 · **執行平台：** Windows 10 / 11 桌上型應用程式；伺服器自架（Docker）

[![Website](https://img.shields.io/badge/Website-cityshield.extarvision.com-4DB6A4?style=for-the-badge)](https://cityshield.extarvision.com/)

---

## 工作經歷

### 允和科技股份有限公司 · 3 年

**軟體工程師 | 系統工程師**　`2026.02 – 2026.10` · 高雄 · 混合辦公

- 處理現場實際問題並提供技術支援
- 培養系統層級的除錯與故障排除能力
- 能快速定位跨層問題（硬體、網路、軟體）

**駐點研發工程師 | 消防 5G 進階應用場域（國家級計畫）**　`2025.07 – 2026.01` · 南投消防訓練中心 · 混合辦公

- 負責國家級 5G 智慧消防訓練場域的系統維護、營運與架構優化
- 分析並解決高度不穩定系統中的結構性問題
- 建立系統模型，持續改善整體架構與穩定性
- 於高壓場合（包含長官視察與展示情境）提供技術支援

**軟體工程師**　`2023.11 – 2025.06` · 高雄 · 實體辦公

- XR / VR 整合（Unity、OpenXR）
- 網路與資料傳輸（TCP/IP、WebSocket、RTSP）

### 工研院電光所

**Unity 軟體工程師（實習）**　`2023.03 – 2023.08` · 高雄 · 實體辦公

- 參與 Unity 專案開發與應用實作

---

## 參與專案計畫

**屏東海生館 — 影像串流平台**　`2024.10 – 2025.02`

1. 建置多螢幕影像串流顯示系統，支援控制室即時監控
2. 設計影像資料串流與顯示控制邏輯
3. 優化系統效能與穩定性，確保即時顯示品質

**EdgeLink：IoT 邊緣閘道系統**　`2024.10`

1. 設計並實作邊緣閘道（Edge Gateway）系統，解決多台 IoT 裝置與多個用戶端之間的資料整合與分發問題
2. 建立以 TCP 為基礎的多來源匯入、多端分發（fan-out）架構，支援多台裝置即時連線與穩定的資料轉發
3. 設計連線管理與資料路由機制，處理長連線與多用戶端同步問題
4. 打造可擴充的資料管線架構，降低後端系統耦合並提升整體穩定性

**大型 VR 訓練場域 — 南投消防訓練中心**　`2023.06 – 2024.06`

1. 參與國家級多人 VR 訓練系統開發（最多支援 20 人同時訓練）
2. 整合動作捕捉、5G 通訊與 XR 技術，實現低延遲的多人互動
3. 負責系統整合與效能優化，解決網路、硬體、軟體之間的跨層問題

**VR 訓練系統整合（消防喵子）**　`2024.04 – 2024.05`

1. 設計實體設備與 VR 系統的整合方案
2. 建立實體操作與虛擬環境之間的同步機制
3. 實作虛實映射，提升訓練真實感

**多級電磁線圈加速器**　`2022.03 – 2023.05`

1. 設計並實作多級電磁線圈加速系統，提升發射速率與效率
2. 開發大電流脈衝驅動電路（MOSFET/IGBT），精準控制通電時序
3. 開發韌體（MCU），管理線圈觸發、同步與安全機制
4. 進行電磁場與能量轉換效率的測試與優化（時序與效率調校）
5. 完成硬體、韌體與控制邏輯的整體系統整合

---

## Tech Stack

**韌體 / 硬體**

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)

**語言 / 應用**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Unity](https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)

**資料庫**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Microsoft SQL Server](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**雲端 / DevOps**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**AI 與工程方法**

- 本地 AI 模型部署
- AI 工作流設計
- AI Agent 開發
- 維運智慧體（AIOps）
- 軟體設計方法

---

## 開源專案

### EdgeLink Server

輕量 IoT 協議橋接伺服器，讓 ESP32 / Arduino 資料直接傳到 Unity。

- TCP / UDP 多 Port 管理
- 自訂 Mask 協議解析
- 瀏覽器 Web 管理介面
- Unity UPM SDK，支援設備斷線偵測

[![EdgeLink-Server](https://img.shields.io/badge/EdgeLink--Server-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Extra/EdgeLink-Server)
