<p align="center"><a href="GALLERY.md"><img src="assets/ui/hero.jpg" width="100%" alt="Doula 4.2.3 · 深色景深菜单与内容过滤"></a></p>

<p align="center"><a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/releases/download/2026123205-4.2.3/Doula-4.2.3.apk"><img alt="下载 APK" src="assets/badges/down.svg" height="30"></a> <a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/releases/download/2026123205-4.2.3/Doula-4.2.3.zip"><img alt="下载 ZIP" src="assets/badges/zip.svg" height="30"></a> <a href="https://t.me/Doula_LSPosed/4"><img alt="Telegram" src="assets/badges/tg.svg" height="30"></a></p>
<p align="center"><a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/releases/latest"><img alt="Stable  4.2.3" src="assets/badges/release.svg" height="30"></a> <a href="#安装与升级"><img alt="应用宝  410701" src="assets/badges/douyin.svg" height="30"></a> <a href="#安装与升级"><img alt="Android 13+" src="assets/badges/android.svg" height="30"></a> <a href="#安装与升级"><img alt="ARM64" src="assets/badges/chip.svg" height="30"></a> <a href="#安装与升级"><img alt="API 102" src="assets/badges/layers.svg" height="30"></a></p>
<p align="center"><a href="#rust-核心"><img alt="Rust core" src="assets/badges/rust.svg" height="30"></a> <a href="SHA256SUMS"><img alt="SHA-256" src="assets/badges/shield.svg" height="30"></a> <a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/issues"><img alt="反馈问题" src="assets/badges/help.svg" height="30"></a> <a href="https://github.com/jhihhe"><img alt="@Jhihhe" src="assets/badges/person.svg" height="30"></a></p>

# Doula 4.2.3 · Rust 核心与景深菜单

**仅支持应用宝渠道的抖音 41.7.0（410701）。** 其他渠道即使版本号相同，也不在支持范围内。

修复短剧切集时头像、按钮和文字重影。　[详细更新日志](CHANGELOG.md)

Doula 的 Rust 核心负责 GIF 帧编码、媒体格式识别，以及部分播放和内容过滤计算。

全屏沉浸保留完整画面，液态玻璃菜单跟随手势切换。支持本地礼物预览、无水印保存、消息防撤回和自动续火花。礼物效果仅自己可见，不会实际送出。

长按视频进入「Doula 设置」，轻点 11 张分类卡片中的任意一张即可调整选项。按住时高光跟随指尖，切换手势标签时滑块跟着移动。收起搜索后，继续从原来的位置浏览。

<p>
<a href="#夜间黑色"><img src="assets/actions/gallery.svg" alt="界面图鉴"></a>
<a href="#rust-核心"><img src="assets/actions/estimate.svg" alt="提速预估"></a>
<a href="#完整功能"><img src="assets/actions/functions.svg" alt="完整功能"></a>
<a href="#安装与升级"><img src="assets/actions/install.svg" alt="安装与升级"></a>
<a href="#doula-pro"><img src="assets/actions/license.svg" alt="Pro 授权"></a>
<a href="BUG-REPORT.md"><img src="assets/actions/guide.svg" alt="反馈"></a>
</p>

## 版本与下载

<p>
<a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/releases/download/2026123205-4.2.3/Doula-4.2.3.apk"><img src="assets/actions/apk.svg" alt="下载 APK"></a>
<a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/releases/download/2026123205-4.2.3/Doula-4.2.3.zip"><img src="assets/actions/zip.svg" alt="ZIP 备用下载"></a>
<a href="SHA256SUMS"><img src="assets/actions/sha256.svg" alt="校验值"></a>
<a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/releases/tag/2026123205-4.2.3"><img src="assets/actions/release.svg" alt="发行说明"></a>
<a href="https://t.me/Doula_LSPosed/4"><img src="assets/actions/telegram-download.svg" alt="Telegram 下载话题"></a>
<a href="CHANGELOG.md"><img src="assets/actions/changes.svg" alt="查看详细更新日志"></a>
</p>

正式版 `4.2.3`　·　版本码 `2026123205`　·　Android 13 及以上　·　ARM64　·　LSPosed API 102

## 夜间黑色

在「更多设置 → 日夜模式」选择「夜间黑色」。下方 10 张 OPPO 实机图分层展示菜单卡片，点击可放大。

<a href="GALLERY.md"><img src="assets/actions/photos.svg" alt="逐张查看"></a>

<p align="center"><a href="assets/ui/01-home.jpg"><img src="assets/ui/01-home.jpg" alt="11 类设置，一屏看清 · 点开卡片逐层调整，也能直接搜索选项" width="49%"></a> <a href="assets/ui/02-playback.jpg"><img src="assets/ui/02-playback.jpg" alt="连播还是暂停，自己选 · 设置长视频提醒，按作者和时段调整倍速" width="49%"></a></p>

<p align="center"><a href="assets/ui/03-filters.jpg"><img src="assets/ui/03-filters.jpg" alt="让推荐页更合心意 · 多选视频类型，再按文案和点赞数筛选" width="49%"></a> <a href="assets/ui/04-gestures.jpg"><img src="assets/ui/04-gestures.jpg" alt="四个区域，四套手势 · 双击下载，长按分享，按顺手的位置安排" width="49%"></a></p>

<p align="center"><a href="assets/ui/05-video.jpg"><img src="assets/ui/05-video.jpg" alt="把画面留给视频 · 保留画面比例，用实时毛玻璃填满留白" width="49%"></a> <a href="assets/ui/06-progress.jpg"><img src="assets/ui/06-progress.jpg" alt="时间标签，放得刚好 · 拖动滑块，调整播放时间的字号和位置" width="49%"></a></p>

<p align="center"><a href="assets/ui/07-navigation.jpg"><img src="assets/ui/07-navigation.jpg" alt="首页只留常用入口 · 改标签名称，调导航高度和背景透明度" width="49%"></a> <a href="assets/ui/08-live.jpg"><img src="assets/ui/08-live.jpg" alt="礼物特效，先在本机看 · 预览礼物与换装效果，不会送达主播" width="49%"></a></p>

<p align="center"><a href="assets/ui/09-messages.jpg"><img src="assets/ui/09-messages.jpg" alt="谁能看到已读，由你选 · 分账号设置例外名单，语音和视频来电可静音" width="49%"></a> <a href="assets/ui/10-profiles.jpg"><img src="assets/ui/10-profiles.jpg" alt="一套配置，一个场景 · 深夜切到黑色模式，换机时带走常用设置" width="49%"></a></p>

## Rust 核心

**处理四区手势配置，预计能省下约八成时间。** 4.2.3 用 Rust 直接生成四个区域的手势配置。界面层也做了优化，查找弹窗时会跳过没有资源编号的控件。

<picture>
  <source media="(max-width: 680px)" srcset="assets/doula-4-estimate-mobile.png">
  <img width="100%" src="assets/doula-4-estimate.png" alt="Doula 4.0 开发期单步耗时的乐观预估。301 个模拟节点未命中时，弹窗控件查找耗时减少 98.1%。四区手势配置整理减少 81.5%，设置搜索未命中减少 76.4%，文章过滤规则读取减少 68.2%，购物标签匹配减少 59.2%，单个分享选项解析减少 49.0%，弹幕和菜单选项判断减少 34.3%，画质档位筛选减少 18.6%。">
</picture>

图中沿用 4.0 开发期的单步数据，选取表现较好的测试场景。R1 数据来自 Android 隔离测试，Mac 数据来自桌面函数测试。

## 完整功能

**13 类 · 130 个条目**　点击图卡直达分类。带金色 **Pro** 标记的功能需要授权，点击标记可查看说明。

前 11 类与「Doula 设置」同序。第 12 类在作品页使用，第 13 类在桌面 Doula 中管理。

<p align="center">
<a href="#01播放控制"><picture><source media="(min-width: 480px)" srcset="assets/catalog/01.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/01.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/01.svg 1.4x"><img src="assets/catalog/01.svg" alt="01 播放控制，7 项"></picture></a>
<a href="#02播放进度"><picture><source media="(min-width: 480px)" srcset="assets/catalog/02.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/02.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/02.svg 1.4x"><img src="assets/catalog/02.svg" alt="02 播放进度，4 项"></picture></a>
<a href="#03视频画面与信息"><picture><source media="(min-width: 480px)" srcset="assets/catalog/03.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/03.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/03.svg 1.4x"><img src="assets/catalog/03.svg" alt="03 视频画面与信息，11 项"></picture></a>
<a href="#04评论区"><picture><source media="(min-width: 480px)" srcset="assets/catalog/04.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/04.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/04.svg 1.4x"><img src="assets/catalog/04.svg" alt="04 评论区，7 项"></picture></a>
<a href="#05直播与礼物"><picture><source media="(min-width: 480px)" srcset="assets/catalog/05.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/05.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/05.svg 1.4x"><img src="assets/catalog/05.svg" alt="05 直播与礼物，17 项"></picture></a>
<a href="#06首页与导航"><picture><source media="(min-width: 480px)" srcset="assets/catalog/06.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/06.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/06.svg 1.4x"><img src="assets/catalog/06.svg" alt="06 首页与导航，15 项"></picture></a>
<a href="#07侧栏"><picture><source media="(min-width: 480px)" srcset="assets/catalog/07.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/07.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/07.svg 1.4x"><img src="assets/catalog/07.svg" alt="07 侧栏，6 项"></picture></a>
<a href="#08内容过滤"><picture><source media="(min-width: 480px)" srcset="assets/catalog/08.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/08.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/08.svg 1.4x"><img src="assets/catalog/08.svg" alt="08 内容过滤，7 项"></picture></a>
<a href="#09手势操作"><picture><source media="(min-width: 480px)" srcset="assets/catalog/09.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/09.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/09.svg 1.4x"><img src="assets/catalog/09.svg" alt="09 手势操作，5 项"></picture></a>
<a href="#10消息与隐私"><picture><source media="(min-width: 480px)" srcset="assets/catalog/10.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/10.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/10.svg 1.4x"><img src="assets/catalog/10.svg" alt="10 消息与隐私，16 项"></picture></a>
<a href="#11更多设置"><picture><source media="(min-width: 480px)" srcset="assets/catalog/11.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/11.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/11.svg 1.4x"><img src="assets/catalog/11.svg" alt="11 更多设置，15 项"></picture></a>
<a href="#12作品与媒体工具"><picture><source media="(min-width: 480px)" srcset="assets/catalog/12.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/12.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/12.svg 1.4x"><img src="assets/catalog/12.svg" alt="12 作品与媒体工具，13 项"></picture></a>
<a href="#13桌面与授权"><picture><source media="(min-width: 480px)" srcset="assets/catalog/13.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/13.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/13.svg 1.4x"><img src="assets/catalog/13.svg" alt="13 桌面与授权，5 项"></picture></a>
<a href="GALLERY.md"><picture><source media="(min-width: 480px)" srcset="assets/catalog/photos.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/photos.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/photos.svg 1.4x"><img src="assets/catalog/photos.svg" alt="实机图鉴，10 张实拍"></picture></a>
<a href="#doula-pro"><picture><source media="(min-width: 480px)" srcset="assets/catalog/license.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/license.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/license.svg 1.4x"><img src="assets/catalog/license.svg" alt="Pro 授权与设备"></picture></a>
<a href="FEATURES.md"><picture><source media="(min-width: 480px)" srcset="assets/catalog/index.svg 1x"><source media="(max-width: 359px)" srcset="assets/catalog/index.svg 1.65x"><source media="(max-width: 479px)" srcset="assets/catalog/index.svg 1.4x"><img src="assets/catalog/index.svg" alt="独立功能索引"></picture></a>
</p>

### <img src="assets/features/01.svg" width="28" alt="">　01　播放控制

长视频用 1.5 倍，关注的作者保留原速。

- **播完后**　`自动连播（视频、图集及直播跳转）` `播完自动暂停`
- **播放方式**　`默认播放倍速` `后台播放`
- **提醒与定时**　`定时退出` `长视频时长提醒`
- **自动规则**　`智能播放规则`&nbsp;<a href="#doula-pro"><img src="assets/actions/pro.svg" alt="Pro" align="middle"></a>

<a href="GALLERY.md#02连播还是暂停自己选"><img src="assets/actions/screen.svg" alt="播放控制实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/02.svg" width="28" alt="">　02　播放进度

时间标签可调高低，给底部导航留出空间。

- **时间标签**　`进度条时间显示`
- **外观与位置**　`播放时间颜色` `播放时间字号` `播放时间纵向位置`

<a href="GALLERY.md#06时间标签放得刚好"><img src="assets/actions/screen.svg" alt="播放进度实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/03.svg" width="28" alt="">　03　视频画面与信息

保留原比例。开启全屏沉浸时，用视频的实时模糊画面填充留白。

- **画面**　`完整显示短视频` `全屏沉浸`&nbsp;<a href="#doula-pro"><img src="assets/actions/pro.svg" alt="Pro" align="middle"></a> `优先高清`
- **发布信息**　`显示发布时间` `显示发布地`
- **文字样式**　`发布时间颜色` `发布地颜色` `发布信息字号` `彩虹文字`&nbsp;<a href="#doula-pro"><img src="assets/actions/pro.svg" alt="Pro" align="middle"></a>
- **搜索与合集**　`隐藏相关搜索并调整布局` `相关搜索与合集条背景透明`

<a href="GALLERY.md#05把画面留给视频"><img src="assets/actions/screen.svg" alt="视频画面与信息实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/04.svg" width="28" alt="">　04　评论区

显示具体日期，点赞和踩可先确认。

- **点赞与踩**　`隐藏评论点赞` `点赞前确认` `隐藏评论踩按钮` `踩前确认`
- **日期与时间**　`显示具体评论时间` `自定义评论日期格式`
- **设置入口**　`评论区快捷设置`

<a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/05.svg" width="28" alt="">　05　直播与礼物

在本机回放礼物与皮肤特效。模拟数值仅在本机显示，不会给主播送礼。

- **直播间**　`显示直播在线人数`
- **本机模拟**　`本地礼物模式与真实送礼拦截` `虚拟钻石余额` `本地财富等级`
- **特效与换装**　`礼物特效本地回放` `DIY 换装预览` `商城皮肤预览` `本场皮肤库回放`
- **礼物管理**　`按礼物价值降序排列` `稀有礼物捕获库`
- **连发与重置**　`自定义连发次数与间隔` `停止连发` `重置本地贡献与余额`
- **榜单与播报**　`本机观众榜与贡献同步` `入场横幅与大礼播报` `重放入场横幅`
- **诊断**　`礼物诊断日志管理（复制、分享、导出、清空）`

<a href="GALLERY.md#08礼物特效先在本机看"><img src="assets/actions/screen.svg" alt="直播与礼物实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/06.svg" width="28" alt="">　06　首页与导航

把常用标签留在首页，播放和暂停时分别调节控件透明度。

- **标签管理**　`顶栏标签隐藏` `顶栏标签改名` `首页标签净化` `底栏标签隐藏`
- **背景**　`顶部背景透明` `底部背景透明`
- **控件透明度**　`顶栏透明度（播放与暂停）` `底栏透明度（播放与暂停）` `视频控件透明度（播放与暂停）`
- **导航与状态栏**　`底部导航高度` `系统导航栏透明` `隐藏系统导航栏` `隐藏状态栏` `个人主页隐藏底部导航`
- **刷新**　`首页刷新确认`

<a href="GALLERY.md#07首页只留常用入口"><img src="assets/actions/screen.svg" alt="首页与导航实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/07.svg" width="28" alt="">　07　侧栏

保留需要的工具，悬浮倍速按钮可拖动或锁定。

- **界面精简**　`视频控件隐藏（含弹幕、关注、唱片等）` `分享菜单项目隐藏`
- **快捷操作**　`连播快捷按钮显隐` `侧栏不喜欢按钮与确认`
- **悬浮倍速**　`悬浮倍速按钮与拖动` `位置锁定（悬浮倍速）`

<a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/08.svg" width="28" alt="">　08　内容过滤

文案试匹配可先看命中结果。高级过滤同一栏任选其一，不同栏须同时满足。作者白名单只豁免高级过滤。

- **视频类型**　`视频类型过滤（直播、图文、广告、长视频、推荐卡片、推荐商家、空文案、AI 互动、音乐、全景、购物）`
- **推荐筛选**　`文案正则过滤` `推荐流最低点赞数` `文章过滤` `开屏广告过滤`
- **规则验证**　`文案试匹配（免费）`
- **高级过滤**　`组合条件与作者白名单`&nbsp;<a href="#doula-pro"><img src="assets/actions/pro.svg" alt="Pro" align="middle"></a>

<a href="GALLERY.md#03让推荐页更合心意"><img src="assets/actions/screen.svg" alt="内容过滤实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/09.svg" width="28" alt="">　09　手势操作

左上、右上、左下、右下分别配置。下载区的手势优先。

- **分区设置**　`四区域双击动作` `四区域长按动作`
- **快捷动作**　`双击下载` `关注确认` `长按复制简介`

<a href="GALLERY.md#04四个区域四套手势"><img src="assets/actions/screen.svg" alt="手势操作实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/10.svg" width="28" alt="">　10　消息与隐私

已读例外名单按账号单独保存。自动续火花默认关闭，旧设置由本人确认后导入。

- **消息状态**　`消息防撤回` `禁用已读回执` `已读白名单` `手动标记已读` `禁用输入状态上报`
- **语音与表情**　`语音转发` `保存语音` `保存消息表情`
- **会话信息**　`查看消息信息` `查看群聊附加信息`
- **来电与存档**　`语音与视频来电静音` `阅后消息存档` `存档管理`
- **聊天互动**　`自动续火花` `骰子点数选择` `猜拳手势选择`

<a href="GALLERY.md#09谁能看到已读由你选"><img src="assets/actions/screen.svg" alt="消息与隐私实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/11.svg" width="28" alt="">　11　更多设置

在不同场景间切换配置。导入后先另存，不会立即替换正在使用的方案。

- **入口与外观**　`模块总开关` `设置分类与搜索` `日夜主题` `液态玻璃外观（实验）`
- **更新与适配**　`屏蔽抖音检测更新` `查看宿主适配版本` `重新扫描 DEX`
- **缓存与维护**　`清除模块缓存` `恢复默认设置` `复制安装 ID`
- **服务与显示**　`GitHub 检查与下载更新` `交流群入口` `设置跑马灯开关`
- **配置管理**　`多套配置方案`&nbsp;<a href="#doula-pro"><img src="assets/actions/pro.svg" alt="Pro" align="middle"></a> `配置备份与迁移`&nbsp;<a href="#doula-pro"><img src="assets/actions/pro.svg" alt="Pro" align="middle"></a>

<a href="GALLERY.md#10一套配置一个场景"><img src="assets/actions/screen.svg" alt="更多设置实机图"></a> <a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/12.svg" width="28" alt="">　12　作品与媒体工具

在视频、图集、评论或头像所在页面调用。可用选项取决于内容类型和访问权限。

- **查看与复制**　`视频信息` `图片信息` `复制作品文案`
- **音视频**　`下载视频` `下载音乐`
- **图文与实况**　`保存当前图文页` `选图保存` `长图查看与保存` `实况照片保存`
- **评论与头像**　`评论图片保存` `评论实况与视频保存` `动态表情保存为 GIF` `头像保存`

<a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

### <img src="assets/features/13.svg" width="28" alt="">　13　桌面与授权

抖音侧栏打开「Doula 设置」，点击搜索框下的「开通 Pro」。也可在桌面 Doula 首页打开授权页。

Doula Pro **¥39.99/年**，高级赞助 **¥199.99/年**。两档均含 Pro，支持两台设备。自愿赞助不含 Pro。付款后查看爱发电私信，按下方说明激活或续费。[开通与续费说明](#doula-pro)

- **方案与激活**　`爱发电赞助与年费选择` `订单领码` `激活本机` `赠码转付费`
- **授权与设备**　`同步授权与离线使用` `查看与解绑设备` `复制激活码`

<a href="#完整功能"><img src="assets/actions/jump.svg" alt="返回目录"></a>

## 安装与升级

1. 确认使用应用宝渠道抖音 **41.7.0（410701）**。设备需为 Android 13 及以上的 ARM64 设备，框架需支持现代 Xposed API 102。
2. 下载并校验 APK。ZIP 解压后得到同一个 APK。同签名可直接覆盖安装，保留原有数据。
3. 在 LSPosed 中启用 Doula，作用域仅勾选抖音 `com.ss.android.ugc.aweme`。完整重启抖音，从侧栏或长按普通视频进入「Doula 设置」。
4. 从 4.0 以前的版本升级，请按当前账号重新勾选已读例外名单。自动续火花默认关闭，首次进入可自行确认是否导入旧设置。

## Doula Pro

普通播放、媒体保存、普通文字配色、文案试匹配与本地礼物预览等基础功能免费。Pro 提供全屏沉浸、彩虹文字、智能播放规则、高级内容过滤、多套配置和配置备份与迁移。

- 从抖音「Doula 设置 → 开通 Pro」或桌面 Doula 选择方案。Pro 为 ¥39.99／年，支持两台设备。高级赞助为 ¥199.99／年。**自愿赞助不含 Pro 权益。**
- 付款前核对档位和金额。若打开赞助页，选择 **1 年**并保留自动填写的留言。若打开电铺，购买对应年度商品一份。付款后查看爱发电私信。首次激活时，把激活码粘贴到「激活与设备」，点「激活本机」。
- 10 分钟后仍未收到私信，保留预填留言的赞助订单可在原机点「订单领码」。电铺订单请用付款账号私信创作者并提供订单号，无需重复购买。
- 同一爱发电账号两档共用 Pro 到期日。有效期内买任一档顺延一年，已过期则从本次核单入账起算。同档沿用原码，跨档各有独立激活码，每码最多绑定两台设备。原绑定保留，已激活的设备点「同步授权」即可。换账号购买单独计时。
- 赠码用户可点「激活付费码」。旧版没有此按钮时，请先在绑定设备列表中解绑本机赠码。请妥善保管激活码，勿公开订单号、核单留言、设备标识或聊天记录。

## 反馈与来源

<p>
<a href="BUG-REPORT.md"><img src="assets/actions/guide.svg" alt="反馈教程"></a>
<a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/issues/new/choose"><img src="assets/actions/issue.svg" alt="提交问题"></a>
<a href="https://t.me/Doula_LSPosed"><img src="assets/actions/telegram.svg" alt="Telegram 交流"></a>
<a href="CHANGELOG.md"><img src="assets/actions/changes.svg" alt="更新日志"></a>
</p>

<p>
<a href="https://github.com/jhihhe/Doula-Douyin-LSPosed"><img src="assets/actions/home.svg" alt="项目主页"></a>
<a href="https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula"><img src="assets/actions/module.svg" alt="模块仓库"></a>
<a href="SECURITY.md"><img src="assets/actions/privacy.svg" alt="安全与隐私"></a>
<a href="NOTICES.md"><img src="assets/actions/notices.svg" alt="组件与许可"></a>
<a href="AI-USAGE-POLICY.md"><img src="assets/actions/terms.svg" alt="使用声明"></a>
</p>

<a href="https://github.com/jhihhe"><img src="assets/actions/author.svg" alt="维护 @Jhihhe"></a>
