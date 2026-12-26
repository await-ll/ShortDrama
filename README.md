# ShortDrama

短剧播放器 Android TV 客户端发布仓库。

> 本仓库**不保存项目源码**，仅用于：
> - 发布 APK（GitHub Releases）
> - 提供在线更新版本清单（`version.json`）
> - 展示各页面截图
>
> 本项目为**第三方非官方开源学习项目**，与字节跳动等官方平台无任何关联，仅供学习交流，禁止商业用途。使用前请阅读 [免责声明](DISCLAIMER.md)，项目按 [MIT License](LICENSE) 开源。

## 参考项目与网站

本项目在协议研究、界面交互与功能实现过程中参考了以下开源项目与网站：

- [yangbin1322/hongguo-player](https://github.com/yangbin1322/hongguo-player)
- [hongguoduanju.com](https://hongguoduanju.com/)

以上内容仅作为学习研究与技术实现参考，相关代码、素材、接口及内容权利归各自权利人所有；本项目与上述项目及网站无隶属、合作或授权关系。

## 下载安装

- 最新版本：[Releases](https://github.com/await-ll/ShortDrama/releases/latest)
- 当前版本：`v1.0.10`（versionCode `10010`）
- 支持 Android TV / Android 6.0+（armeabi-v7a）
- 在线更新清单：`https://raw.githubusercontent.com/await-ll/ShortDrama/main/version.json`
- 直连下载镜像：https://await-nginx.iepose.cn/shortdrama/

## 功能特性

- 沉浸式首页推荐流，上下键切换推荐剧、自动预取/预加载；首集播完自动进入播放页续播第二集
- 推荐页快速起播缓冲 + 相邻剧集详情预取缓存，起播/切剧更快更稳
- 应用名称「短剧播放器 TV」，深色影院风格界面与金色竖屏卡片图标
- 推荐页展示评分、热度、点赞数与收藏数，简介通栏两行展示
- 分类、榜单（两列）、新剧、搜索（含筛选与分页）
- 详情页选集与首集预取；播放页多清晰度、倍速、睡眠定时
- 详情页播放按钮支持选择「上次剧集 / 从第一集开始」，无观看记录直接播第一集
- 播放页 HUD 底部功能统一为图标 + 状态值：清晰度/选集/系列剧/倍速/弹幕/点赞/收藏/评论/睡眠
- 点赞/收藏缺省计数显示 0 并实时更新；系列剧推荐列表与未上线季预约
- 播放页右上角定时时钟：每半小时整点前后 10 秒显示 HH:mm
- 右侧评论抽屉：头像、楼层回复缩进、分页加载
- 弹幕：进度驱动、表情图标、轨道防重叠；平滑播放时钟逐帧插值，滚动顺滑不卡顿
- 弹幕点赞数：白色空心爱心 + 常规字重数字，0 时隐藏
- 打开应用自动检测更新，发现新版本弹出更新弹窗；更新检查与 APK 下载优先 NAS 镜像（https://await-nginx.iepose.cn/shortdrama/），失败自动回退 GitHub
- 设置页设备信息展示真实本机品牌/型号/Android 版本，并标注固定接口签名设备档案
- 选集 48dp 紧凑 chip 网格，已看/观看中/当前播放以淡色区分，未观看浅色描边
- 历史页进入详情自动补齐分集观看状态；推荐页返回确认，1.8 秒内双击返回直退
- 收藏/历史/预约/追更/账号扫码登录与同步
- 追更页（追更的剧 / 更新的剧）、预约页（已上线（xx）/ 未上线（xx）计数）
- 抽屉点击登录直接全屏二维码扫码登录；历史分页加载与失败重试
- 统一标题与二级筛选/管理/展开筛选同行大间距布局；网格首帧预判列数防闪动
- 检查更新说明按序号展示，下载时显示进度条
- 在线更新（GitHub Releases）
- 应用图标与 Android TV 横幅（Banner）

## 应用图标

<img src="screenshots/17_app_icon.png" width="160" alt="应用图标">

金色竖屏短剧卡片 + 播放键，深空蓝渐变底，适配 Android TV 桌面与圆形图标。

## 页面截图

| 首页 | 侧边菜单 |
| --- | --- |
| ![首页](screenshots/01_home.png) | ![侧边菜单](screenshots/02_drawer.png) |

| 分类 | 榜单 |
| --- | --- |
| ![分类](screenshots/03_category.png) | ![榜单](screenshots/04_rank.png) |

| 找剧 | 新剧 |
| --- | --- |
| ![找剧](screenshots/05_search.png) | ![新剧](screenshots/06_new_release.png) |

| 收藏 | 历史 |
| --- | --- |
| ![收藏](screenshots/07_favorite.png) | ![历史](screenshots/08_history.png) |

| 预约 | 设置 |
| --- | --- |
| ![预约](screenshots/09_reserve.png) | ![设置](screenshots/10_settings.png) |

| 设置（滚动） | 剧集详情 |
| --- | --- |
| ![设置滚动](screenshots/11_settings_scrolled.png) | ![详情](screenshots/12_detail.png) |

| 播放页 | 播放 HUD |
| --- | --- |
| ![播放](screenshots/13_player.png) | ![HUD](screenshots/14_player_hud.png) |

| 评论抽屉 | 竖屏视频适配 |
| --- | --- |
| ![评论](screenshots/15_comments.png) | ![竖屏播放](screenshots/16_vertical_player.png) |

| 追更 · 更新的剧 | 预约 · 已上线 | 预约 · 未上线 |
| --- | --- | --- |
| ![追更](screenshots/18_follow_updates.png) | ![预约已上线](screenshots/19_reserve_online.png) | ![预约未上线](screenshots/20_reserve_offline.png) |

| 播放 HUD（图标化） | 选集观看状态 |
| --- | --- |
| ![HUD 图标](screenshots/21_player_hud_icons.png) | ![选集状态](screenshots/22_episode_watch_status.png) |

| 历史页进详情观看态 | 系列剧推荐 |
| --- | --- |
| ![历史观看态](screenshots/23_history_episode_status.png) | ![系列剧推荐](screenshots/24_series_recommend.png) |

| 未上线季已预约 | 播放起点选择 |
| --- | --- |
| ![系列剧已预约](screenshots/25_series_reserved.png) | ![播放起点](screenshots/26_play_choice.png) |

| 推荐页播完自动续播第二集 | 打开应用自动检测更新 |
| --- | --- |
| ![自动续播第二集](screenshots/27_auto_next_episode.png) | ![自动更新弹窗](screenshots/28_auto_update.png) |

| 设置 · 设备信息（真实本机 + 固定签名档案） |
| --- |
| ![设备信息](screenshots/29_device_info.png) |

## 开源协议

本项目基于 [MIT License](LICENSE) 开源（第三方素材、接口及内容除外）。

## 免责声明

- 本项目为个人开源学习与技术交流项目，**非官方应用**，与字节跳动、抖音及其关联公司没有任何关联，未获其授权、认可或赞助。
- 本项目不制作、不存储、不传播任何影视内容，应用内展示的内容均来自第三方公开网络接口，版权归原权利人所有；本项目不保证接口的可用性、稳定性或合法性。
- 本项目仅供个人学习、技术研究与非商业交流使用，**严禁任何商业用途**；建议下载安装后 24 小时内删除，长期观看请支持正版。
- 登录态、播放偏好与历史记录仅保存在本地设备，本项目不会主动收集、上传或出售个人信息。
- 本项目按“现状”提供，不附带任何保证；因使用或无法使用本项目产生的任何直接或间接损失及法律风险，均由使用者自行承担。
- 若权利人认为本项目存在侵权或不妥之处，请通过本仓库 Issues 联系，我们将及时处理或移除相关内容。

完整条款请阅读 [DISCLAIMER.md](DISCLAIMER.md)。一旦下载、安装或使用本项目，即视为你已阅读、理解并同意本免责声明及开源协议的全部内容。
