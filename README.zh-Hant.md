# Alvara Drive

[English](README.md) · **工程樣板** · 進度更新至 2027 年 1 月 1 日

Alvara Drive 是一款 4G 車載監測裝置，會將附有採樣時間的讀數上傳至 **TavinConnects**。完成設定後，即使手機不在車內，裝置仍可透過流動網絡上報。你可以查看車輛最後通訊時間、過往 GPS 定位及相容藍牙配件的讀數。

[![觀看 48 秒產品介紹](media/Cover-zh.jpg)](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-zh.mp4)

**[觀看 48 秒產品介紹 ↗](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-zh.mp4)** · MP4 · 1080p

**開發進度** — 實體樣板已透過 4G 上傳資料，獲授權的 AI 助手亦已成功讀取雲端記錄。配套 App 正在測試。目前有一台樣板的 USB 反覆斷線，車測暫停。恢復供電後能否在無人操作下穩定重啟，仍待驗證。

## 07 號貨車的油費為甚麼由 $500 升至 $580？

示例中，獲授權的 AI 助手向 TavinDevices 查詢 GPS 和引擎記錄，再比對車隊提供的里程表記錄及油單。額外里程佔 $50，油價上升佔 $20，另外多用的 5 公升按四月油價計算佔 $10。記錄顯示怠速時間增加，調度員可進一步核對裝卸區的等候時間，單憑這些數據無法判定司機責任。

[![觀看繁體中文車隊案例](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Fleet-zh.jpg)](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-Fleet-zh.mp4)

**[觀看繁體中文車隊案例 ↗](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-Fleet-zh.mp4)** · 1:04 · 1080p

## 可以查看甚麼？

| 想知道的事 | 使用方式 | 目前限制 |
| --- | --- | --- |
| 車輛今天有上線嗎？ | 在 TavinConnects 選車，比對最後通訊時間與各項讀數的採樣時間。 | 裝置剛上線，胎壓等資料仍可能是上一次讀數。 |
| 車輛最後在哪裏？ | 查看已記錄的 GPS 位置和時間。 | 需要有效定位。室內、斷電或失去網絡覆蓋時，記錄可能有空缺。 |
| 引擎有甚麼數據？ | 配對相容的低功耗藍牙（BLE）OBD2 轉接器，收集引擎轉速等讀數。 | 可讀項目視乎車款及轉接器。 |
| 四條輪胎上次何時回報？ | 將相容的藍牙胎壓感應器（TPMS）配對到各輪位，再查看讀數。 | 感應器可能休眠。輪位須按感應器編號或逐輪喚醒確認。 |
| 可以請 AI 助手代查嗎？ | 選定車輛並授權支援的助手，再問「部車上次幾時上線？胎壓係幾時量嘅？」 | 助手可查的內容取決於授權範圍和已上傳的資料。車主可撤銷授權。 |
| 可以要求拍照嗎？ | 配備相機的樣板支援單次拍照。 | 拍攝穩定性仍在測試，未提供連續視訊。 |

## 哪些已經驗證？

- **實板上傳** — 樣板已透過 4G 上傳裝置狀態。一次台架測試中，連續 11 筆記錄的採樣時間相隔 60 秒。雲端收到資料的時間會受網絡影響，實際更新頻率未有保證。
- **AI 助手讀取** — 一次唯讀測試中，Muse 和 Codex 讀到相同的裝置採樣時間及運行時長。其他助手和權限組合仍須逐一測試。
- **實車驗證中** — GPS 定位品質、OBD2 相容性、四輪胎壓配對及單次拍照仍需在不同車款和使用情況下驗證。
- **台架測試中** — 已用電池模擬器量度不同電壓下的耗電。電量估算、低電保護及透過 TavinConnects 進行藍牙韌體更新的邏輯已通過軟件測試，完整實機流程尚待驗證。

## 使用條件

樣板需要車上供電、有效的流動數據服務、相容的 4G 網絡覆蓋及 TavinConnects 帳戶。首次設定要用附近的藍牙手機。讀取引擎及胎壓資料需要相容配件，部分原廠感應器採用的通訊協議可能未獲支援。

## 恢復車測前的驗收項目

1. 找出 USB 斷線原因，確認恢復供電後能自動開機。
2. 實測新版電源管理在低電量及電壓回升時的表現。
3. 用手機 App 在實板測試藍牙更新、中斷及恢復。
4. 確認新讀數能傳至 TavinConnects，並驗證獲授權的助手能分辨新舊資料。

本儲存庫只提供公開產品說明。韌體原始碼及安裝映像均維持私有。
