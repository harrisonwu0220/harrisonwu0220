# 吳宗翰 Harrison Wu｜系統整合工程師

把 ERP、硬體設備與 AI 串在一起，減少工作流程中常見的人工錯誤。

目前任職於歐奎鬧有限公司（品牌：歐迎萬系統整合、歐諾影像）。老闆與客戶洽談需求後和我討論方向，系統規劃由我主導、部分想法來自老闆；開發、部署到客戶導入由我負責執行。

📧 harrisonwu0220@icloud.com

> 以下第 1–9 項與第 11 項是工作上的專案，原始碼屬於公司、沒有公開。
>
> 我從 2026 年 7–8 月開始與 AI（Claude）協作開發；第 8–11 項是在那之前完成的，全部手動開發。

---

## 技術一覽

| 類別 | 項目 |
|---|---|
| ERP 與系統整合 | Odoo 20（模組開發、API 串接、Webhook）、電子發票 Turnkey（MIG 4.1）、QNAP QVR、VIVOTEK、SOYAL 門禁 |
| 伺服器與部署 | Docker／Docker Compose、Windows、Linux（SSH、常用指令與基礎維護）、PostgreSQL（pgvector）、Cloudflare Tunnel／Access、CUPS／IPP |
| 網路與儲存 | VLAN 分隔內部與訪客網路、QNAP 網管交換器、UniFi Wi-Fi 7 基地台、QNAP QVPN 遠端存取、QNAP NAS、自動備份與還原 |
| 程式語言 | Python、PowerShell、C/C++、SQL |
| 開發流程 | Git／GitHub、技術文件與 SOP 撰寫 |
| AI | MCP Server 開發（串接 REST API）、Claude（Skills、Plugins）、Ollama 地端 LLM |
| 色彩與影像 | Calman、ColourSpace、Imatest、colour-science、DaVinci Resolve、Assimilate Live FX、DIT |
| 嵌入式 | ARM MCU、UART／I2C／SPI、Arduino、ESP32、Raspberry Pi、PCB Layout |

---

## 1. 台灣電子發票 Odoo 模組（財政部 Turnkey）

**讓 Odoo 直接開立、上傳電子發票，不必透過加值中心。**

- 發票過帳後自動取號，並產生 MIG 4.1 格式的 XML，交給 Turnkey 上傳到財政部大平台。
- 涵蓋開立、作廢、註銷、折讓、空白字軌，B2B 與 B2C 都支援；B2C 包含手機條碼、自然人憑證、捐贈碼等載具。
- 每 10 分鐘讀回 Turnkey 的上傳結果；遇到上傳錯誤、平台退回或傳輸卡住，會自動建立待辦提醒；每天自動和大平台對帳。
- 可以在正式資料庫內直接做 Turnkey 自行檢測：日記帳決定發票是測試還是正式，並有精靈一鍵建立測試環境。
- 能產生 A4 與 57mm 感熱紙電子發票證明聯，內含 Code39 條碼與雙 QR Code。

**工程實踐**：79 項自動化測試；推送到發布分支時，GitHub Actions 會依 CHANGELOG 自動建立版本與 Release；另外寫了 Turnkey 安裝手冊和客戶端自行檢測 SOP。

`Python` `Odoo 20` `PostgreSQL` `XML (MIG 4.1)` `GitHub Actions`

```mermaid
flowchart LR
    A["Odoo 發票過帳"] -- "F0401 / F0501 / G0401 XML" --> B["Turnkey 工作目錄"]
    B --> C["Turnkey"] -- "上傳" --> D["財政部大平台"]
    C -- "上傳結果寫入" --> E[("Turnkey DB")]
    E -- "唯讀帳號，每 10 分鐘" --> A
```

---

## 2. QVR Face × Odoo 考勤門禁 API Gateway

**員工走到門口刷臉，同時開門並在 Odoo 完成打卡。**

- 人臉辨識由 QNAP QVR Face Insight 負責；我開發的是串接 QVR Face、監視器與 Odoo 的 API Gateway。
- QVR Face 認出員工時會通知閘道，閘道一次做兩件事：
  - 觸發 VIVOTEK 攝影機的數位輸出，經 SOYAL 門禁控制器打開陽極鎖
  - 透過 Odoo JSON-2 API 寫入員工考勤
- 有防止重複打卡的機制：同一個人短時間內被連續辨識，只算一次；上下班打卡之間也設有最短間隔。
- 依《勞動基準法施行細則》第 17 條，自動把跨午夜的班次修正為加班；先產生預覽，確認後才寫入。
- 附硬體接線圖與完整的部署文件。

`Python` `Docker` `Odoo JSON-2 API` `QNAP QVR` `VIVOTEK` `SOYAL`

```mermaid
flowchart LR
    CAM["VIVOTEK 攝影機"] -- RTSP --> QVR["QVR Face Insight"]
    QVR -- "辨識事件" --> GW["閘道 (Docker)"]
    GW -- "數位輸出" --> CAM --> DOOR["SOYAL 門禁 → 陽極鎖"]
    GW -- "JSON-2 API" --> ODOO["Odoo 考勤"]
```

---

## 3. 印刷機聯網閘道

**為印刷業打造的機聯網方案：讓印刷廠在 Odoo 裡管理每台印刷機的工單狀態與用料。**

目標是同時支援有 JDF／JMF 的工業印刷機，以及只能透過 IPP／CUPS 連線的數位印刷機。公司目前能實機測試的只有 Canon PRO-300，而這類數位印刷機透過 IPP 就能取得用料狀態與列印佇列，所以第一階段先做 IPP／CUPS。

- Odoo 工單狀態變成「進行中」時，會用 Webhook 通知閘道；閘道下載作品檔，產生附有 QR Code 的作業單，再依工單數量列印。
- 容器內建 CUPS，以免驅動的 IPP Everywhere 送印，目前已在 Canon PRO-300 上實測。
- 追蹤每個列印工作直到結束，把結果寫回 Odoo 製造單；每 5 分鐘讀一次墨水量與機台狀態，墨水過低或停機時通知工作中心。
- 規劃中：用 JSON 記錄印刷廠每台機台的型號、IP、支援的印刷樣板與紙張類型；之後有機會和工業印刷機供應商安排實機測試時，再加入 JDF／JMF，管理更多廠牌的機台。

`Python` `Docker` `CUPS` `IPP` `Odoo Webhook` `JSON-2 API`

```mermaid
flowchart LR
    A["Odoo 工單開始"] -- Webhook --> B["閘道 (Docker)"]
    B -- "讀取工單與作品檔" --> A
    B -- "CUPS → IPP" --> C["印刷機"]
    C -- "工作狀態、墨水量" --> B
    B -- "列印結果、停機警示" --> A
```

---

## 4. Odoo 20 Enterprise 容器化部署

**在一台 Windows 主機上安全地對外提供 ERP，不需要固定 IP，也不必開放連接埠。**

- 用 Docker Compose 組合 Odoo、PostgreSQL 17（含 pgvector）與 cloudflared。
- 透過 Cloudflare Tunnel 提供正式 HTTPS，並以 Cloudflare Access 控管誰能連線；資料庫不對外開放。
- PowerShell 腳本排程自動備份到 NAS：正式資料庫每日一次、保留 120 份，測試資料庫每週一次、保留 30 份；另外寫了還原與升級 SOP。
- 啟用 pgvector，讓 Odoo 的 AI 功能可以使用。

`Docker Compose` `PostgreSQL` `Cloudflare Zero Trust` `PowerShell`

---

## 5. AI 共用知識庫（Obsidian + MCP）

**讓地端與雲端 AI、以及同事們，都能共用同一個公司知識庫。**

- 在 Docker 上部署 24 小時運作的 Obsidian，透過 MCP 讓 Claude、Codex、Gemini 與地端 AI 讀寫知識庫。
- 權限分成兩級，以 JWT 驗證：受信任的 AI 可以讀寫整個知識庫；自主代理全部可讀，但只能寫入指定資料夾。
- 每 10 分鐘自動用 Git commit，任何 AI 做的修改都能還原；同事可以用桌面版 Obsidian，經 CouchDB 即時同步；每週自動備份到 NAS。

`Docker Compose` `MCP` `JWT` `CouchDB` `Git` `Python` `PowerShell`

---

## 6. Assimilate Live FX MCP Server

**讓 AI 能看懂 Live FX 調色專案：瀏覽專案、看畫面截圖、匯出 LUT。**

- 動工前先規劃分期 Roadmap：第一期唯讀（瀏覽專案、看截圖、匯出 LUT），後續再加入節點參數控制。
- 用 Python 開發的 MCP Server，透過 Live FX REST API 提供 12 個工具。
- 安全設計：只允許連線到本機，而且預設唯讀；自動化測試會檢查除了輸出畫面和 LUT 以外沒有寫入動作。
- 開發過程中找到 Live FX 9.9 的 access key 問題：只要設定 access key，所有 REST 請求都會被斷線。我把重現步驟整理成文件，也想好了替代做法。

`Python` `MCP` `REST API` `pytest`

---

## 7. DaVinci Resolve 多機素材自動同步（Claude plugin）

**把拍攝現場多台攝影機與錄音的素材，自動分軌並對齊時間軸。**

- 依機身序號、型號、Reel、檔名等線索判斷素材來自哪一台機器，並以「同一台機器的素材時間不可重疊」交叉檢查。
- 先讀場記表，再依序比對 TC、建立時間、語音轉文字與音波互相關；同步優先用打板，沒有打板才比對波形。
- 不更動既有素材與時間軸：先輸出乾跑報告，確認後才建立。
- 採用 MIT 授權。

`Claude Plugin` `MCP` `DaVinci Resolve API` `ffmpeg` `NumPy／SciPy`

---

## 8. Color Space View：色域覆蓋率分析工具

**一眼看出螢幕或攝影機的色域，涵蓋了 Rec.709、DCI-P3、Rec.2020 等標準色域的多少比例。**

- 內建 colour-science 的數十種標準色域，也能輸入 RGB 原色與白點座標，自訂色域。
- 可以在 CIE 1931 xy 和 CIE 1976 u′v′ 兩種色度圖之間切換。
- 用多邊形交集計算目標色域對各參考色域的覆蓋率。
- 用 Tkinter 做成圖形介面，並封裝成 Windows 與 macOS 安裝檔，讓公司同事不用安裝 Python 也能使用。

`Python` `colour-science` `Shapely` `Matplotlib` `Tkinter`

![Color Space View：DCI-P3 對 BT.709、BT.2020、Adobe RGB 的覆蓋率](images/color-space-view.png)

---

## 9. ChangeFileName：拍攝檔批次更名與檔號檢查工具

**替公司拍攝案處理大量連拍照片：先依規定格式改檔名，確認沒有重複或缺漏後才正式更名。**

- **背景**：客戶規定了檔名格式，而拍攝時每隔幾秒就拍一張。結果檔名混用空白、點、底線等分隔符號，還出現同一秒重複的檔案（例如 `…_55 1.CR2`）。
- 統一分隔符號、縮寫色卡名稱（White → Wt、Black → Bk），並依機位（CamA／B／C）自動帶入分類名稱；機位與分類名稱都可以自訂。
- **改名前先比對檔號**：
  - 找出重複的檔案
  - 依各機位的連拍秒數推算缺漏的檔號，跨分鐘時的進位也會處理
- 修改前、修改後、重複、缺漏四個清單並排預覽，確認無誤才執行更名。
- 持續迭代到 v1.2，並封裝成 Windows 執行檔。

`Python` `Tkinter` `PyInstaller`

![ChangeFileName：改名前後預覽與重複、缺漏檔號清單](images/changefilename.png)

---

## 10. Sway Light 互動燈具（盛群盃參賽作品）

**兼具照明、氣氛燈與藍牙音響的燈具：可以用觸控滑條或手機 App 切換模式，音樂模式會用 FFT 把音訊轉成頻譜，顯示在 LED 上。我負責 ARM MCU 韌體、電路設計與 PCB Layout。**

![Sway Light 成品與 App 控制](images/swaylight-app.jpg)

- 主控板以盛群 HT32F52352（ARM Cortex-M0+）為核心，整合藍牙音訊模組、雙聲道功放、WS2812B LED 燈條與 Wi-Fi 模組。
- 用 PDMA 搭配 SPI 模擬 WS2812B 需要的時序訊號，驅動 320 顆 RGB LED。
- 半圓形 16 鍵觸控滑條：單指左右滑動調亮度，雙指縮放調整 LED 顯示範圍。
- 用 EasyEDA 繪製電路圖與 PCB，並送 JLCPCB 打樣。

**主控板電路圖**

![Sway Light 主控板電路圖](images/swaylight-mcu-sch.png)

| 主控板 PCB | 觸控滑條 PCB |
|---|---|
| ![Sway Light 主控板 PCB](images/swaylight-mcu-pcb.png) | ![Sway Light 觸控滑條 PCB](images/swaylight-touchkey-pcb.png) |

| 觸控手勢操作 | 成品 |
|---|---|
| ![觸控滑條手勢操作](images/swaylight-touch-gesture.jpg) | ![Sway Light 成品](images/swaylight-lamp.jpg) |

`C` `ARM Cortex-M0+` `PDMA／SPI` `FFT` `EasyEDA` `PCB Layout` → [sway-light-ht32f52352](https://github.com/Sway-Light/sway-light-ht32f52352)

---

## 11. 影像工程實務：螢幕校色與鏡頭檢測

**以專業工具確保拍攝現場與後製的色彩一致。**

- 以 Calman、Light Illusion ColourSpace 搭配 K10-A、CR-250 等校色器，為高階監看螢幕校色。
- 以 Imatest 拍攝 eSFR ISO、Dynamic Range 等測試圖表，檢測鏡頭的銳利度、雜訊、色調與動態範圍。
- 依案件需求支援拍攝現場技術組，擔任攝影助理與 DIT。

| 螢幕校色（Calman） | 鏡頭檢測（Imatest） |
|---|---|
| ![以 Calman 為監看螢幕校色](images/calibration.jpg) | ![以 Imatest 測試圖表檢測鏡頭](images/lens-test.jpg) |

`Calman` `ColourSpace` `Imatest` `DIT`

---

## 學歷

- 國立臺灣科技大學 光電工程研究所 碩士（2023）：2023 前瞻智慧資訊應用國際研討會論文優選獎
- 大同大學 電機工程學系 學士（2021）：芬蘭交換學生
