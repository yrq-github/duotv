# 双屏TV duoTV V1.3

双屏TV是一款为安卓双屏掌机设计的直播与影视点播应用。一屏播放，一屏浏览频道、搜索和选集，也可以一键交换两屏。**永久免费。**

支持**大雕 Retroid Pocket Duo、中雕 Retroid Pocket Duo Lite Plus、小雕 Retroid Pocket Duo Lite、索尔 Thor、AYANEO Pocket DS** 等安卓双屏掌机。

## 下载

[下载 V1.3 APK](https://github.com/yrq-github/duotv/releases/download/v1.3/duoTV-V1.3.apk) · [V1.3 更新记录](https://github.com/yrq-github/duotv/releases/tag/v1.3) · [历史版本](https://github.com/yrq-github/duotv/releases)

V1.3 可覆盖升级，保留订阅、收藏等数据。

## V1.3 更新

- **远程添加订阅**。在「设置 → 订阅管理 → 远程添加」开启接收，用同一网络内的手机或电脑打开掌机显示的地址，输入配对码后提交订阅链接，或粘贴 M3U、TXT、JSON 内容。
- **直播源兼容**。支持 M3U／M3U8 频道列表、带 `#genre#` 分组的 TXT 列表，以及 TVBox 单仓配置中可直连的直播列表。
- **点播源兼容**。支持 CMS 采集站的 JSON／XML 接口和直连 HTTP 点播接口。TVBox 单仓保留兼容的直连节点，多仓支持 `urls` 和 `storeHouse` 目录并可逐级打开。依赖 Spider、JAR、JS 或 Python 爬虫的节点会自动过滤。
- **订阅迁移**。首次安装的订阅列表为空，覆盖旧版会保留订阅和收藏。旧版默认直播源以「TV直播源」显示，可修改或删除。

## V1.22 更新

相较 V1.00 实验版：

- **闪退修复**：修复下屏点击影视节点下拉框闪退，节点及筛选下拉框统一支持触屏和手柄操作，并修正相关弹窗的窗口类型冲突。
- **输入法修复**：修复下屏输入法无法调起的问题；键盘弹出时保持正常字号和按钮大小，输入框自动避让；退出输入框、点击空白处或按 B 时自动收起键盘，切换输入框时保持打开。
- **第三方桌面兼容**：优化游典、DDScitra 等第三方桌面下的双屏显示，修复息屏亮屏后页面被桌面覆盖、恢复播放只有声音没有画面等问题。
- **播放历史**：按源记录，支持清空历史和收藏。
- **播放栏优化**：有播放内容时显示，点击可返回当前影片选集；源不对应时提示，新增清空播放屏按钮。
- **手势快进快退**：影视播放时，左右滑动播放屏调整进度。
- **布局与外观**：支持左右、上下布局，顶部分类横向滑动；标准、大、超大三档字体，以及跟随系统、日间、夜间模式。
- **设置与订阅管理**：设置改为侧边分类，订阅直接展示列表；支持修改、删除、使用和刷新，当前源置顶；新增订阅保存后返回源列表，不自动启用。
- **底部提示栏**：可在设置中开关，也可长按提示栏隐藏。
- **在线更新**：检测到新版本后，可直接下载 GitHub 发布的 APK，显示下载进度，支持取消和重试；下载超时或失败时给出提示，下载完成并校验后打开系统安装界面。
- **播放与性能优化**：改善播放和返回应用时声音短暂切错屏的问题，优化首播缓冲、详情缓存和后台占用；直播短暂断流支持限次自动重连。

## 应用截图

| 上下布局 | 布局设置 |
| --- | --- |
| ![上下布局](docs/images/v110-top.png) | ![布局设置](docs/images/v110-settings.png) |

以下为 V1.00 界面截图，供参考。

| 播放画面 | 频道列表 |
| --- | --- |
| ![播放画面](docs/images/playback.png) | ![频道列表](docs/images/channels.png) |

![影视与动漫列表](docs/images/vod.png)

## 简单操作

- 触屏或方向键选择内容，A 播放，B 返回；L1/R1 翻页，L2/R2 切换线路。
- 双击播放画面暂停或继续；单击显示换屏按钮，影视左右滑动快退、快进。
- 操作屏按 Home 可回桌面，播放继续；播放屏按 Home，两屏回桌面并暂停。
- 列表优先读取缓存，需要更新时点击“刷新源”。

## 内容源

订阅地址可在「设置 → 订阅管理」手动添加，也可通过「远程添加」提交。首次安装的订阅列表为空。

| 源名称 | 内容 | 订阅地址 | 是否内置 |
| --- | --- | --- | --- |
| 旧版 TV直播源（easy_tv_live） | 直播频道 | https://raw.githubusercontent.com/aiyakuaile/easy_tv_live/main/temp | 否 |
| 非凡影视 | 影视、动漫与短剧点播 | https://api.ffzyapi.com/api.php/provide/vod/from/ffm3u8/ | 否 |
| IPTV-org 中国频道 | 直播 | https://iptv-org.github.io/iptv/countries/cn.m3u | 否 |
| IPTV-org 中文频道 | 直播 | https://iptv-org.github.io/iptv/languages/zho.m3u | 否 |
| IPTV-org 电影频道 | 电影直播，以海外频道为主 | https://iptv-org.github.io/iptv/categories/movies.m3u | 否 |
| 牛虎单仓（点播） | TVBox 单仓，可直连点播节点及直播列表 | https://gh-proxy.org/https://raw.githubusercontent.com/niubihu1/tvbox/main/1.json | 否 |
| 牛虎精选多仓 | TVBox 多仓，`storeHouse` | https://gh-proxy.org/https://raw.githubusercontent.com/niubihu1/tvbox/main/tv8.json | 否 |
| 牛虎自用仓库 | TVBox 多仓，`urls`（TXT 文件） | https://gh-proxy.org/https://raw.githubusercontent.com/niubihu1/tvbox/main/%E8%87%AA%E7%94%A8%E4%BB%93%E5%BA%93.txt | 否 |
| 牛虎独立直播 | TXT 分组直播列表 | https://gh-proxy.org/https://raw.githubusercontent.com/niubihu1/tvbox/main/live.txt | 否 |

内容和可用性以各源为准，其他影视、动漫、短剧源可自行添加。

## 作者与反馈

双屏TV作者B站：[真系有料](https://space.bilibili.com/3461572838034339)

**Bug反馈、掌机交流企鹅群：970709221**

反馈问题时，请附上应用版本、设备型号和复现步骤，方便排查。

许可与第三方署名见 [LICENSE](LICENSE) 和 [NOTICE.txt](NOTICE.txt)。
