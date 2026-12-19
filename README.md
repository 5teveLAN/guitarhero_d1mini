# 吉他英雄養成樹（Guitar Hero D1 Mini）

物聯網課程 114-1 期末專題：**「用吉他聲養植物」的遊戲化練習系統**。

把聲音感測器放在吉他音箱旁，偵測到足夠時長與強度的吉他聲才累積練習時間；達成當日目標後，透過繼電器驅動抽水馬達自動澆水。系統也會偵測「目標未達成卻突然變濕」的人工偷澆水行為並發出警告。

- 核心控制器：**ESP8266 D1 Mini**
- 雲端：**Blynk**（手機 App 設定目標、即時顯示）、**Discord Webhook**（通知）、**ThingSpeak**（長期數據紀錄，選用）
- 專題文件：[`吉他英雄養成樹.pdf`](吉他英雄養成樹.pdf)（計畫書）、[`slides.pdf`](slides.pdf)（簡報）

## 運作邏輯

1. 手機 Blynk App 設定每日目標分鐘數（Virtual Pin `V0`，預設 30 分鐘）。
2. 每秒偵測聲音：
   - 最新版（`src/main.cpp`）：讀 `A0` 上的音訊訊號，取 50ms 內峰對峰值（Peak-to-Peak），超過靈敏度門檻即視為練習中。
   - 舊版（`d1mini.cpp`）：讀數位聲音感測器輸出 `HIGH` 即計時。
3. 練習中每秒累加 `practiceTime`，並把分鐘數寫到 Blynk `V2`。
4. 土壤狀態即時回報到 Blynk `V1`（`1` = 濕、`0` = 乾）。
5. 達成目標 && 土壤乾燥 && 今日尚未澆水 → 繼電器 `HIGH` 3 秒啟動馬達 → 發 Discord 通知 → 鎖定今日任務。
6. 透過 Blynk `WidgetRTC` 取得日期，跨日自動重置練習時間與今日澆水權限。
7. **防弊**：目標未達成時若土壤從乾（`HIGH`）突然變濕（`LOW`），發 Discord 警告「偵測到偷澆水！」。

## 硬體接腳

### 最新版：`src/main.cpp`

| 訊號 | D1 Mini 腳位 | 說明 |
|---|---|---|
| 音訊輸入 | `A0` | 3.5mm 音訊／聲音感測器 Analog Out |
| 繼電器 | `D2` | 控制抽水馬達 |
| 土壤感測器（數位） | `D5` | 感測器 `D0` 接此腳，`HIGH` = 乾、`LOW` = 濕 |

### 舊版：`d1mini.cpp`

| 訊號 | D1 Mini 腳位 | 說明 |
|---|---|---|
| 聲音感測器（數位） | `D1` | Digital Out，`HIGH` 判定為練習中 |
| 繼電器 | `D2` | 控制抽水馬達 |
| 土壤感測器（類比） | `A0` | Analog Out |

### 測試程式

- `src/d1mini.cpp`：土壤數位訊號（`D5`）測試，Serial 印出 `HIGH`/`LOW` 與 `A0` 類比參考值。
- `src/arduino.cpp`：Arduino Uno 聲音前處理（讀 `A0` 峰對峰值，有聲音時在 pin 2 輸出 `HIGH` 給 D1 Mini）。
- 根目錄 `main.cpp`：D1 Mini 硬體測試模式，只用 Serial 顯示聲音脈衝次數與練習狀態，不連網。

## 建置與燒錄

1. 以 **Arduino IDE** 或 **PlatformIO** 建立 ESP8266 專案（Board：`LOLIN(WEMOS) D1 R2 & mini` 或同系列 ESP8266 板）。
2. 安裝套件／函式庫（Arduino IDE 的 Library Manager）：
   - **Blynk**（`BlynkSimpleEsp8266.h`、`WidgetRTC.h`）
   - **ThingSpeak**（`ThingSpeak.h`，目前最新版上傳已註解，可選）
3. 複製對應版本的程式碼，修改檔頭的設定區後燒錄：
   - Blynk：`BLYNK_TEMPLATE_ID`、`BLYNK_TEMPLATE_NAME`、`BLYNK_AUTH_TOKEN`
   - Wi-Fi：`ssid`、`pass`
   - Discord：`discord_webhook` URL
   - ThingSpeak：`myChannelNumber`、`myWriteAPIKey`（僅舊版使用）
4. 開啟 Serial Monitor（115200 baud）觀察狀態輸出。

> ⚠️ 版本注意：`src/main.cpp` 是最新且功能最完整的版本（音訊類比偵測、RTC 跨日重置、防偷澆水）。
> 目前 `src/main.cpp` 中 Discord 的 `http.POST(payload)` 與 ThingSpeak 上傳皆被註解掉，若需要通知／上傳請自行取消註解。
>
> ⚠️ 隱私提醒：`d1mini.cpp`、`src/main.cpp` 內含 Blynk Token、Wi-Fi 密碼與 Discord Webhook 等敏感資訊，推送到公開 repo 前請先換成自己的值或改用未提交的設定檔。

## 檔案總覽

| 檔案 | 說明 |
|---|---|
| `src/main.cpp` | **最新版完整程式**：D1 Mini + Blynk + RTC + Discord（+ ThingSpeak 選用） |
| `d1mini.cpp` | 舊版完整程式（數位聲音感測器 + 土壤類比） |
| `main.cpp` | 根目錄的硬體測試版（只輸出 Serial，不連網） |
| `src/d1mini.cpp` | 土壤數位感測器測試 |
| `src/arduino.cpp` | Arduino Uno 聲音偵測前置處理 |
| `吉他英雄養成樹.pdf` | 期末專題計畫書 |
| `slides.pdf` | 專題簡報 |

## 已知限制／備註

- 根目錄 `main.cpp` 的停止練習判斷寫成 `lastSoundTime - now > MAX_SILENCE`（unsigned 反向相減），實際會立刻判定停止，應為 `now - lastSoundTime`；`soilCheck()` 的 `lastMoistureCheckTime - now` 也有相同問題。此檔為早期測試版，最新版 `src/main.cpp` 已不使用此邏輯。
- 需求原案中的手機推播提醒（太久沒練習的通知）與 ThingSpeak 網頁圖表目前僅保留程式接口，未完整啟用。
- 土壤感測器建議使用電容式，電阻式易腐蝕；抽水馬達需獨立電源並經繼電器驅動。
