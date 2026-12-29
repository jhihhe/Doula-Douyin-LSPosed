<p align="center"><a href="GALLERY.md"><img src="assets/ui/hero.jpg" width="100%" alt="Doula 4.0 · 深色景深菜单与内容过滤"></a></p>

<p align="center"><a href="https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/download/2026123190-4.0/Doula-4.0.apk"><img alt="下载 APK" src="assets/badges/down.svg" height="30"></a> <a href="https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/download/2026123190-4.0/Doula-4.0.zip"><img alt="下载 ZIP" src="assets/badges/zip.svg" height="30"></a> <a href="https://t.me/Doula_LSPosed/4"><img alt="Telegram" src="assets/badges/tg.svg" height="30"></a></p>
<p align="center"><a href="https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/latest"><img alt="Stable  4.0" src="assets/badges/release.svg" height="30"></a> <a href="#安装与升级"><img alt="应用宝  410701" src="assets/badges/douyin.svg" height="30"></a> <a href="#安装与升级"><img alt="Android 13+" src="assets/badges/android.svg" height="30"></a> <a href="#安装与升级"><img alt="ARM64" src="assets/badges/chip.svg" height="30"></a> <a href="#安装与升级"><img alt="API 102" src="assets/badges/layers.svg" height="30"></a></p>
<p align="center"><a href="#rust-核心"><img alt="Rust core" src="assets/badges/rust.svg" height="30"></a> <a href="SHA256SUMS"><img alt="SHA-256" src="assets/badges/shield.svg" height="30"></a> <a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/issues"><img alt="反馈问题" src="assets/badges/help.svg" height="30"></a> <a href="https://github.com/jhihhe"><img alt="@Jhihhe" src="assets/badges/person.svg" height="30"></a></p>

# Doula 4.0 · 全新景深菜单

**仅支持应用宝渠道的抖音 41.7.0（410701）。** 其他渠道即使版本号相同，也不在支持范围内。

长按视频就能调倍速、改手势、筛选推荐内容。4.0 把设置收进 11 张分类卡片，点开后，正在调整的面板浮在前景，下面的分类依然看得见。轻转手机能看到景深变化，边缘光带可以单独关闭。

[界面图鉴](#夜间黑色)　·　[Rust 实测](#rust-核心)　·　[完整功能](#完整功能)　·　[安装与升级](#安装与升级)　·　[Pro 授权](#doula-pro)　·　[反馈](BUG-REPORT.md)

## 版本与下载

[**下载 APK**](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/download/2026123190-4.0/Doula-4.0.apk)　·　[ZIP 备用下载](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/download/2026123190-4.0/Doula-4.0.zip)　·　[校验值](SHA256SUMS)　·　[发行说明](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/tag/2026123190-4.0)　·　[Telegram 下载话题](https://t.me/Doula_LSPosed/4)

正式版 `4.0`　·　版本码 `2026123190`　·　Android 13 及以上　·　ARM64　·　LSPosed API 102

## 夜间黑色

在「更多设置 → 日夜模式」选择「夜间黑色」。下面 10 张图取自 OPPO 实机，按原界面把卡片分层展示。点击图片放大，或[逐张查看](GALLERY.md)。

<p align="center"><a href="assets/ui/01-home.jpg"><img src="assets/ui/01-home.jpg" alt="11 类设置，一屏看清 · 点开卡片逐层调整，也能直接搜索选项" width="49%"></a> <a href="assets/ui/02-playback.jpg"><img src="assets/ui/02-playback.jpg" alt="连播还是暂停，自己选 · 设置长视频提醒，按作者和时段调整倍速" width="49%"></a></p>

<p align="center"><a href="assets/ui/03-filters.jpg"><img src="assets/ui/03-filters.jpg" alt="让推荐页更合心意 · 多选视频类型，再按文案和点赞数筛选" width="49%"></a> <a href="assets/ui/04-gestures.jpg"><img src="assets/ui/04-gestures.jpg" alt="四个区域，四套手势 · 双击下载，长按分享，按顺手的位置安排" width="49%"></a></p>

<p align="center"><a href="assets/ui/05-video.jpg"><img src="assets/ui/05-video.jpg" alt="把画面留给视频 · 保留画面比例，用实时毛玻璃填满留白" width="49%"></a> <a href="assets/ui/06-progress.jpg"><img src="assets/ui/06-progress.jpg" alt="时间标签，放得刚好 · 拖动滑块，调整播放时间的字号和位置" width="49%"></a></p>

<p align="center"><a href="assets/ui/07-navigation.jpg"><img src="assets/ui/07-navigation.jpg" alt="首页只留常用入口 · 改标签名称，调导航高度和背景透明度" width="49%"></a> <a href="assets/ui/08-live.jpg"><img src="assets/ui/08-live.jpg" alt="礼物特效，先在本机看 · 预览礼物与换装效果，不会送达主播" width="49%"></a></p>

<p align="center"><a href="assets/ui/09-messages.jpg"><img src="assets/ui/09-messages.jpg" alt="谁能看到已读，由你选 · 分账号设置例外名单，语音和视频来电可静音" width="49%"></a> <a href="assets/ui/10-profiles.jpg"><img src="assets/ui/10-profiles.jpg" alt="一套配置，一个场景 · 深夜切到黑色模式，换机时带走常用设置" width="49%"></a></p>

## Rust 核心

**连续保存长表情时，少等一会儿。** 在同一台 OPPO 上，147 帧样例的保存耗时中位数从 6.33 秒降到 4.50 秒，省下约 1.84 秒。64 帧样例省下约 0.41 秒。每组两条路径生成的 GIF 校验值一致。

<img src="assets/gif.svg" width="100%" alt="64 帧 GIF 的保存耗时中位数从 1640.67 ms 降到 1228.58 ms，减少 25.12%。147 帧从 6333.00 ms 降到 4497.34 ms，减少 28.99%。">

同一份 4.0 正式包，在本机测试程序里交替运行 Java 回退路径和 Rust 路径。每个样例每条路径预热 2 次，再计时 10 次。计时包含本机读取、解码、合帧、编码与写入相册，排除外网和界面耗时。

| 使用场景 | 旧版 Doula | 4.0 的变化 |
| --- | --- | --- |
| 保存动态表情 | Java 逐帧编码 | Rust 接手编码，原生处理不可用时可回退到 Java。长动图预计受益更多。 |
| 找到并调整设置 | 逐项浏览列表 | 一屏看清分类，搜索定位选项。多选、分区和试匹配都有直观反馈。 |
| 播放和过滤 | 分开设置倍速与过滤项 | Rust 负责部分计算。可按作者、时段、时长切换倍速，也能组合过滤条件。组合规则属于 Pro。 |
| 换场景、换手机 | 逐项调整常用设置 | Pro 可切换多套方案，导入配置先另存，确认后切换。 |

上图只比较 GIF 保存路径。旧版与 4.0 的整机启动、内存、续航和滚动帧率没有同条件对照数据。

## 完整功能

前 11 组与菜单同序。第 12 组在作品页面使用，第 13 组在桌面 Doula 中使用。标有 **Pro** 的功能需要授权。[独立功能索引](FEATURES.md)

### <img src="assets/features/01.svg" width="28" alt="">　01　播放控制

长视频用 1.5 倍，关注的作者保留原速。

自动连播（视频、图集及直播跳转）　·　播完自动暂停　·　默认播放倍速　·　后台播放　·　定时退出　·　长视频时长提醒　·　智能播放规则 **Pro**

### <img src="assets/features/02.svg" width="28" alt="">　02　播放进度

时间标签可调高低，给底部导航留出空间。

进度条时间显示　·　播放时间颜色　·　播放时间字号　·　播放时间纵向位置

### <img src="assets/features/03.svg" width="28" alt="">　03　视频画面与信息

保留原比例。开启全屏沉浸时，用视频的实时模糊画面填充留白。

完整显示短视频　·　全屏沉浸 **Pro**　·　优先高清　·　显示发布时间　·　显示发布地　·　发布时间颜色　·　发布地颜色　·　发布信息字号　·　彩虹文字 **Pro**　·　隐藏相关搜索并调整布局　·　相关搜索与合集条背景透明

### <img src="assets/features/04.svg" width="28" alt="">　04　评论区

显示具体日期，点赞和踩可先确认。

隐藏评论点赞　·　点赞前确认　·　隐藏评论踩按钮　·　踩前确认　·　显示具体评论时间　·　自定义评论日期格式　·　评论区快捷设置

### <img src="assets/features/05.svg" width="28" alt="">　05　直播与礼物

在本机回放礼物与皮肤特效。模拟数值仅在本机显示，不会给主播送礼。

显示直播在线人数　·　本地礼物模式与真实送礼拦截　·　虚拟钻石余额　·　本地财富等级　·　礼物特效本地回放　·　DIY 换装预览　·　商城皮肤预览　·　本场皮肤库回放　·　按礼物价值降序排列　·　稀有礼物捕获库　·　自定义连发次数与间隔　·　停止连发　·　重置本地贡献与余额　·　本机观众榜与贡献同步　·　入场横幅与大礼播报　·　重放入场横幅　·　礼物诊断日志管理（复制、分享、导出、清空）

### <img src="assets/features/06.svg" width="28" alt="">　06　首页与导航

把常用标签留在首页，播放和暂停时分别调节控件透明度。

顶栏标签隐藏　·　顶栏标签改名　·　首页标签净化　·　底栏标签隐藏　·　顶部背景透明　·　底部背景透明　·　顶栏透明度（播放与暂停）　·　底栏透明度（播放与暂停）　·　视频控件透明度（播放与暂停）　·　底部导航高度　·　系统导航栏透明　·　隐藏系统导航栏　·　隐藏状态栏　·　个人主页隐藏底部导航　·　首页刷新确认

### <img src="assets/features/07.svg" width="28" alt="">　07　侧栏

保留需要的工具，悬浮倍速按钮可拖动或锁定。

视频控件隐藏（含弹幕、关注、唱片等）　·　分享菜单项目隐藏　·　连播快捷按钮显隐　·　侧栏不喜欢按钮与确认　·　悬浮倍速按钮与拖动　·　位置锁定（悬浮倍速）

### <img src="assets/features/08.svg" width="28" alt="">　08　内容过滤

文案试匹配可先看命中结果。高级过滤同一栏任选其一，不同栏须同时满足。作者白名单只豁免高级过滤。

视频类型过滤（直播、图文、广告、长视频、推荐卡片、推荐商家、空文案、AI 互动、音乐、全景、购物）　·　文案正则过滤　·　推荐流最低点赞数　·　文章过滤　·　开屏广告过滤　·　文案试匹配（免费）　·　组合条件与作者白名单 **Pro**

### <img src="assets/features/09.svg" width="28" alt="">　09　手势操作

左上、右上、左下、右下分别配置。下载区的手势优先。

四区域双击动作　·　四区域长按动作　·　双击下载　·　关注确认　·　长按复制简介

### <img src="assets/features/10.svg" width="28" alt="">　10　消息与隐私

已读例外名单按账号单独保存。自动续火花默认关闭，旧设置由本人确认后导入。

消息防撤回　·　禁用已读回执　·　已读白名单　·　手动标记已读　·　禁用输入状态上报　·　语音转发　·　保存语音　·　保存消息表情　·　查看消息信息　·　查看群聊附加信息　·　语音与视频来电静音　·　阅后消息存档　·　存档管理　·　自动续火花　·　骰子点数选择　·　猜拳手势选择

### <img src="assets/features/11.svg" width="28" alt="">　11　更多设置

在不同场景间切换配置。导入后先另存，不会立即替换正在使用的方案。

模块总开关　·　设置分类与搜索　·　日夜主题　·　液态玻璃外观（实验）　·　屏蔽抖音检测更新　·　查看宿主适配版本　·　重新扫描 DEX　·　清除模块缓存　·　恢复默认设置　·　复制安装 ID　·　GitHub 检查与下载更新　·　交流群入口　·　设置跑马灯开关　·　多套配置方案 **Pro**　·　配置备份与迁移 **Pro**

### <img src="assets/features/12.svg" width="28" alt="">　12　作品与媒体工具

在视频、图集、评论或头像所在页面调用。可用选项取决于内容类型和访问权限。

视频信息　·　图片信息　·　复制作品文案　·　下载视频　·　下载音乐　·　保存当前图文页　·　选图保存　·　长图查看与保存　·　实况照片保存　·　评论图片保存　·　评论实况与视频保存　·　动态表情保存为 GIF　·　头像保存

### <img src="assets/features/13.svg" width="28" alt="">　13　桌面与授权

桌面打开 Doula 管理激活与设备。保管好自己的订单号与激活码。

爱发电赞助与年费选择　·　凭订单领取激活码　·　激活码激活　·　同步授权与离线使用　·　查看与解绑设备

## 安装与升级

1. 确认使用应用宝渠道抖音 **41.7.0（410701）**。设备需为 Android 13 及以上的 ARM64 设备，框架需支持现代 Xposed API 102。
2. 下载并校验 APK。ZIP 解压后得到同一个 APK。同签名可直接覆盖安装，保留原有数据。
3. 在 LSPosed 中启用 Doula，作用域仅勾选抖音 `com.ss.android.ugc.aweme`。完整重启抖音，从侧栏或长按普通视频进入「Doula 设置」。
4. 升级后请按当前账号重新勾选已读例外名单。自动续火花默认关闭，首次进入可自行确认是否导入旧设置。

## Doula Pro

普通播放、媒体保存、普通文字配色、文案试匹配与本地礼物预览等基础功能免费。Pro 提供全屏沉浸、彩虹文字、智能播放规则、高级内容过滤、多套配置和配置备份与迁移。

- 在桌面 Doula 中打开「Doula Pro → 选择方案」。Pro 为 ¥39.99／年，支持两台设备。高级赞助为 ¥199.99／年。**自愿赞助不含 Pro 权益。**
- 在爱发电核对方案，选择 **1 年**，保留自动填写的留言。付款后回到发起购买的设备，使用订单号领取激活码，再进入「激活与设备」。
- 同一爱发电账号同档续期，换档单独计时。请妥善保管激活码，勿公开订单号、核单留言、设备标识或聊天记录。

## 反馈与来源

[反馈教程](BUG-REPORT.md)　·　[提交问题](https://github.com/jhihhe/Doula-Douyin-LSPosed/issues/new/choose)　·　[Telegram 交流](https://t.me/Doula_LSPosed)　·　[更新日志](CHANGELOG.md)

[项目主页](https://github.com/jhihhe/Doula-Douyin-LSPosed)　·　[模块仓库](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula)　·　[安全与隐私](SECURITY.md)　·　[组件与许可](NOTICES.md)　·　[使用声明](AI-USAGE-POLICY.md)

维护 [@Jhihhe](https://github.com/jhihhe)
