# 双屏TV duoTV V1.00

双屏TV是一款面向安卓双屏掌机的直播与影视点播应用，将播放画面与频道操作分开，边看视频边浏览内容。默认上屏播放、下屏操作，也可以一键交换两屏。

支持直播频道、影视/动漫/短剧节点、分类搜索、选集、播放进度、线路切换和日夜主题。再次进入直接读取缓存，需要更新时点击顶部“刷新源”。

已在**中雕 Retroid Pocket Duo Lite Plus** 上验证，理论上支持**大雕 Retroid Pocket Duo、小雕 Retroid Pocket Duo Lite** 等安卓双屏掌机，其他机型尚未实测。

## 下载

**建议优先使用实验版；如遇到声音或兼容性问题，再使用稳定版。**

| 版本 | 下载 | 区别 |
| --- | --- | --- |
| 实验版（推荐优先体验） | [下载 APK](https://github.com/yrq-github/duotv/releases/download/v1.00-experimental/duoTV-V1.00-experimental.apk) · [发布说明](https://github.com/yrq-github/duotv/releases/tag/v1.00-experimental) | 增加播放屏音量归属控制，交换屏幕后同步；不需要 Root，支持情况取决于设备系统。 |
| 稳定版 | [下载 APK](https://github.com/yrq-github/duotv/releases/download/v1.00-stable/duoTV-V1.00-stable.apk) · [发布说明](https://github.com/yrq-github/duotv/releases/tag/v1.00-stable) | 使用此前保留的稳定备份，不含本次声音控制改动。 |

**稳定版与实验版的差异：**稳定版保留原有声音处理；实验版调整音频归属，让播放声音跟随播放屏。如遇到问题，请使用稳定版或反馈 Bug。

两版均为 V1.00，使用相同安卓包名和签名，可尝试直接覆盖安装切换。切换前请保存自己的订阅地址。

## 应用截图

以下为 V1.00 在中雕上的实机截图。

| 直播播放 | 频道列表 | 订阅与外观 |
| --- | --- | --- |
| ![直播播放](docs/images/playback.png) | ![频道列表](docs/images/channels.png) | ![订阅与外观](docs/images/settings.png) |

![影视与动漫列表](docs/images/vod.png)

## 使用

- 点击频道或按 A 播放，方向键选择，L1/R1 翻页，L2/R2 切换线路。
- 双击播放画面暂停或继续；单击显示换屏图标，图标可拖动，5 秒后隐藏。
- 操作页按 Home 不影响播放；播放页按 Home 两屏回桌面，返回后保留暂停状态（应用未被系统关闭时）。
- 在设置中添加直播或点播订阅，点播内容选择剧集后播放。

直播源的可用性与线路数量取决于订阅内容。

## 内容源

安装包仅内置默认直播源；其余为可选订阅，在设置中自行添加。

| 源名称 | 内容 | 订阅地址 | 是否内置 |
| --- | --- | --- | --- |
| 默认直播源（easy_tv_live） | 直播频道 | https://raw.githubusercontent.com/aiyakuaile/easy_tv_live/main/temp | 是 |
| 非凡影视 | 影视、动漫与短剧点播 | https://api.ffzyapi.com/api.php/provide/vod/from/ffm3u8/ | 否 |
| IPTV-org 中国频道 | 直播 | https://iptv-org.github.io/iptv/countries/cn.m3u | 否 |
| IPTV-org 中文频道 | 直播 | https://iptv-org.github.io/iptv/languages/zho.m3u | 否 |
| IPTV-org 电影频道 | 电影直播，以海外频道为主 | https://iptv-org.github.io/iptv/categories/movies.m3u | 否 |

支持直连 JSON/XML 与 HTTP 点播接口。内容和可用性以各源为准，AI 影视需自行添加对应源。列表会过滤“支持作者”等推广条目，刷新源后同样生效。

## 作者

双屏TV作者B站：[真系有料](https://space.bilibili.com/3461572838034339)

Bug反馈、掌机交流企鹅群：970709221

许可与第三方署名见 [LICENSE](LICENSE) 和 [NOTICE.txt](NOTICE.txt)。
