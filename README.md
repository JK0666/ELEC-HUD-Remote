# ELEC HUD Remote

**v1.5.2 · CoreELEC / LibreELEC**

Monitor Kodi playback from a phone or computer. Check frame rate, dropped frames and buffering without keeping the Hades on-screen display open, reducing GPU overhead.

[Overview](https://jk0666.github.io/repository.jk0666/ELEC-HUD-Remote.html) · [Add-ons](https://jk0666.github.io/repository.jk0666/) · [Previous versions](https://jk0666.github.io/repository.jk0666/ELEC-HUD-Remote.html#history)

## Download

**[ELEC HUD Remote ↓](https://jk0666.github.io/repository.jk0666/service.le.monitor/service.le.monitor-1.5.2.zip)** · [Roon add-on](https://jk0666.github.io/repository.jk0666/Roon-Remote-for-Kodi.html)

<details>
<summary><strong>简体中文</strong></summary>

用手机查看帧率、掉帧和缓冲情况，无需一直开启 Hades 的屏幕信息栏（OSD），减轻额外渲染负担。

1. 在 Kodi 从插件库安装 **ELEC Hud Monitor**，或选择「从 ZIP 文件安装」。
2. 手机或电脑接入同一可信局域网，在浏览器输入 `http://主机IP:8766`。无需另装应用。请勿将此端口开放至互联网。

### 1.5.2 更新

- 改善剧集详情及同一 Emby 项目的多版本续播，减少重复跳转。挂载 ISO 保留原始路径。连续拖动进度条会合并操作，可立即确认。新增播放阶段、菜单状态及错误详情，修正部分设备无法下载诊断报告。
- 已在 CE AM6B+ 验证 SMB ISO 及剧集连播，LE 本版只做离线验证。CD2 长文件名以模拟路径验证，原设备仍待确认。

### 1.5.1 更新

- 双显卡按实际输出识别 NVIDIA 或核显。分开显示 GPU 与 NVDEC 负载，缺少可靠读数时显示「—」。
- 改善 CD2 ISO 续播及切换影片，连按同一项只启动一次。
- 加强 Emby 动态分库、多版本及蓝光播放列表识别，改善繁简搜索及海报信息。
- 更新亮度记录、画质状态及 Intel 功耗显示。
- 支持 CoreELEC 及 LibreELEC，按驱动提供读数。本版使用 CE／LE 副本及 790 Pro 双显卡诊断数据验证，RTX 5060 显卡坞尚待实机确认。

Hades 3.0 支持实时切换超分。DV 暗部与高光、HDR10 映射亮度与高光细节在确认后于下次播放生效。HDR10 直通不受影响。媒体库、Emby 和 Roon 各保留最近五个不同的搜索词。

### 主要功能

- 查看播放信息、CPU、GPU 和内存使用情况。实际读数取决于硬件和驱动。
- 浏览 Kodi、Emby 媒体库及网盘，管理音乐待播列表，切换播放设备。
- 配合 Roon 插件遥控音乐，也支持 Harmony 控制。

**实时音乐频谱** · 内置模块仅适用于 CoreELEC 21 ARMv7 及 LibreELEC 22 x86-64。

**测试及用户反馈机型** · Intel NUC 11、MINISFORUM UM780 XTX、Ugoos AM6B+、RK3588／RK3588S、PS5。各机型验证范围不同。

</details>

<details>
<summary><strong>繁體中文</strong></summary>

用手機查看幀率、掉幀和緩衝情況，毋須長開 Hades 的畫面資訊欄（OSD），減少額外繪圖負擔。

1. 在 Kodi 從插件庫安裝 **ELEC Hud Monitor**，或選「從 ZIP 檔案安裝」。
2. 手機或電腦連上同一個可信內網，在瀏覽器輸入 `http://主機IP:8766`。毋須另裝 App。請勿將此連接埠開放至互聯網。

### 1.5.2 更新

- 改善劇集詳情及同一 Emby 項目的多版本續播，減少重複跳轉。掛載 ISO 保留原始路徑。連續拖動進度條會合併操作，可立即確認。新增播放階段、選單狀態及錯誤詳情，修正部分裝置無法下載診斷報告。
- 已在 CE AM6B+ 驗證 SMB ISO 及劇集連播，LE 本版只做離線驗證。CD2 長檔名以模擬路徑驗證，原裝置仍待確認。

### 1.5.1 更新

- 雙顯卡按實際輸出辨認 NVIDIA 或內顯。分開顯示 GPU 與 NVDEC 負載，無可靠讀數時顯示「—」。
- 改善 CD2 ISO 續播及切換影片，連按同一項只啟動一次。
- 加強 Emby 動態分庫、多版本及藍光播放清單辨識，改善繁簡搜尋及海報資訊。
- 更新亮度記錄、畫質狀態及 Intel 功耗顯示。
- 支援 CoreELEC 及 LibreELEC，按驅動提供讀數。本版以 CE／LE 副本及 790 Pro 雙顯卡診斷資料驗證，RTX 5060 顯卡塢尚待實機確認。

Hades 3.0 支援即時切換超分。DV 暗部與高光、HDR10 映射亮度與高光細節在確認後於下次播放生效。HDR10 直通不受影響。媒體庫、Emby 及 Roon 各保留最近五個不同的搜尋詞。

### 主要功能

- 查看播放資訊、CPU、GPU 和記憶體用量。實際讀數視硬件和驅動而定。
- 瀏覽 Kodi、Emby 媒體庫及網盤，管理音樂待播清單，切換播放裝置。
- 配合 Roon 插件遙控音樂，亦支援 Harmony 控制。

**即時音樂頻譜** · 隨附模組僅適用於 CoreELEC 21 ARMv7 及 LibreELEC 22 x86-64。

**測試及用戶回饋機型** · Intel NUC 11、MINISFORUM UM780 XTX、Ugoos AM6B+、RK3588／RK3588S、PS5。各機型驗證範圍不同。

</details>

## What’s new in 1.5.2

- Improved episode details and shared Emby resume across versions. Preserves mounted ISO paths and combines successive seeks with an option to confirm immediately. Shows playback stages, menus and errors. Fixed diagnostic downloads on affected devices.
- Tested SMB ISO and episode transitions on CE AM6B+. Offline checks only for this LE build. Long CD2 filenames were simulated and still need testing on the affected device.

## What’s new in 1.5.1

- HUD identifies the active output on systems with integrated and NVIDIA graphics. GPU and NVDEC loads are shown separately. Unavailable readings show “—”.
- Improves CD2 ISO resume and switching videos. Repeated taps share the same pending request.
- Improves Emby dynamic library, edition and Blu-ray playlist matching, Chinese search and poster details.
- Updates brightness history, picture status and Intel power readings.
- Supports CoreELEC and LibreELEC. Readings depend on driver support. Tested with CE and LE copies and 790 Pro diagnostic data. Live RTX 5060 dock testing is pending.

On Hades 3.0, switch upscaling live. Adjust Dolby Vision shadows and highlights or HDR10 brightness and highlight detail for the next playback. HDR10 passthrough bypasses mapping. Library, Emby and Roon each remember the last five distinct searches.

## Setup

1. Install **ELEC Hud Monitor** from the Kodi repository or choose **Install from zip file**.
2. On a phone or computer on the same trusted LAN, open `http://DEVICE-IP:8766` in a browser. No separate app is required. Keep this port off the public internet.

## Features

- View playback details and CPU, GPU and memory usage. Metrics depend on hardware and drivers.
- Browse Kodi and Emby libraries, access cloud storage, manage the music queue and switch devices.
- Control Roon through the companion add-on or use Harmony controls.

**Live music spectrum** · The bundled module targets CoreELEC 21 ARMv7 and LibreELEC 22 x86-64 only.

**Tested or reported by users** · Intel NUC 11, MINISFORUM UM780 XTX, Ugoos AM6B+, RK3588/RK3588S and PS5. Test coverage varies by device.

**Interface languages** · English, Traditional Chinese and Simplified Chinese

<details>
<summary><strong>Screenshots</strong></summary>

**Hades 3.0 picture settings · HUD 1.5.0**

<a href="screenshots/picture-settings.png"><img src="screenshots/picture-settings.png" alt="Live upscaling, Dolby Vision and HDR10 controls" width="320"></a>

**Remote and hardware**

<a href="screenshots/remote.png"><img src="screenshots/remote.png" alt="Remote and hardware" width="320"></a>

**Playback and Dolby Vision**

<a href="screenshots/playback.png"><img src="screenshots/playback.png" alt="Playback and Dolby Vision" width="320"></a>

**Music spectrum**

<a href="screenshots/music.png"><img src="screenshots/music.png" alt="Music spectrum" width="320"></a>

**Cloud storage**

<a href="screenshots/cloud.png"><img src="screenshots/cloud.png" alt="Cloud storage" width="320"></a>

</details>

---

[All add-ons](https://jk0666.github.io/repository.jk0666/) · [Project index](https://jk0666.github.io/repository.jk0666/Profile.html)

Maintained by **JK666**
