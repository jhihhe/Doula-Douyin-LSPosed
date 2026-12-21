<!-- readme-visuals:header:start -->
<p align="center"><img src="readme-assets/banner.svg" alt="Doula — Playback, filtering and personal controls" width="100%"></p>

<p align="center">
  <a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/commits/main"><img src="https://img.shields.io/github/last-commit/jhihhe/Doula-Douyin-LSPosed?style=flat-square&amp;color=fb7185" alt="Last commit"></a>
  <a href="https://github.com/jhihhe/Doula-Douyin-LSPosed/stargazers"><img src="https://img.shields.io/github/stars/jhihhe/Doula-Douyin-LSPosed?style=flat-square&amp;color=fb7185" alt="GitHub stars"></a>
  <a href="https://github.com/jhihhe"><img src="https://img.shields.io/badge/Maintainer-%40Jhihhe-fb7185?style=flat-square" alt="Maintainer: @Jhihhe"></a>
</p>
<!-- readme-visuals:header:end -->

<div align="center">
  
# Doula · 沉浸播放，让画面更出彩

Doula 是适用于抖音的 LSPosed 模块，提供沉浸播放、内容过滤、手势、消息和媒体工具。按自己的习惯调整界面与播放体验。

**全屏控件半透明沉浸播放 · 彩虹弹幕 · 发布时间与发布地**

@Jhihhe · Android 13+ · ARM64 · 现代 Xposed API 102

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.jhihhe.doula?label=Release&color=E65252)](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.jhihhe.doula/total?label=Downloads&color=6C72CB)](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases)
[![Android](https://img.shields.io/badge/Android-13%2B-3DDC84?logo=android&logoColor=white)](#安装与使用)
[![Architecture](https://img.shields.io/badge/架构-ARM64-4682B4)](#安装与使用)
[![Xposed API](https://img.shields.io/badge/Xposed%20API-102-7C4DFF)](#安装与使用)
[![Douyin](https://img.shields.io/badge/抖音-41.6.0%20%28410601%29-FF4757)](RELEASE-3.0.1.md)
[![Feedback](https://img.shields.io/badge/反馈-GitHub%20Issues-24292F?logo=github)](https://github.com/jhihhe/Doula-Douyin-LSPosed/issues)[![Lanzou](https://img.shields.io/badge/历史1.1.4-蓝奏云-0078D4)](https://wwbqb.lanzoul.com/iKpMK4fooaoh)

[Telegram 交流群：@DOULA_LSPOSED](https://t.me/Doula_LSPosed)

[官方发行与下载](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases) · [完整功能](#功能分布) · [更新日志](CHANGELOG.md) · [真实截图](GALLERY.md) · [反馈教程](BUG-REPORT.md)

</div>

## 版本与下载

**Doula 3.0.1 · 2026122192**

**仅支持原版抖音 41.6.0（410601）。** 如果还在使用抖音 41.4，请保留 Doula 2.2。核对版本后可同签覆盖升级，重新确认 LSPosed 作用域并重启抖音。

**3.0.1 修好了底部标签隐藏。** 之前勾了「朋友」和加号，重启后它们可能只换了位置。现在可以直接覆盖安装，重启抖音，之前的勾选会继续生效。要调整就长按视频，打开「Doula 设置 → 首页与导航 → 底部导航菜单」，勾选要隐藏的项目，至少留一个能打开页面的标签。

刚从 2.x 升上来？3.0 系列可以隐藏视频下方的相关搜索，保留入口时也能去掉底色。长按直播画面还能在本机预览礼物和皮肤、回放特效，主播不会收到礼物。打开桌面的 Doula 就能检查 GitHub 更新。

免费功能不用登录。**只有全屏沉浸和彩虹文字需要 Pro。** VIP 和自选赞助不含 Pro。先试试免费功能，再看[3.0 系列上手指南、授权和隐私说明](RELEASE-3.0.1.md)。

[正式版下载](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/tag/2026122192-3.0.1) · [完整更新说明](RELEASE-3.0.1.md) · [全部版本](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases) · [历史验证记录](VALIDATION.md)

[3.0.1-preview.1 预览版](https://github.com/Xposed-Modules-Repo/io.github.jhihhe.doula/releases/tag/2026122193-3.0.1-preview.1) 与正式版功能相同，版本码更高，安装后不能直接覆盖降回 3.0.1。日常使用建议选择正式版。

## 功能分布

![Doula 3.0.1 的 11 类功能与操作](doula-3.0.1-features.svg)

按使用场景归类，共 **122 项**，其中有 5 项赞助与授权操作。只有**全屏沉浸**和**彩虹文字**需要 Pro。彩虹文字涵盖文字弹幕、发布时间与发布地。

同一功能的档位、区域和菜单子选项合并统计。以下按用户可见的功能和独立操作列出，实际效果取决于抖音版本、页面和设备。详见[适配与验证范围](RELEASE-3.0.1.md)。

<details>
<summary>展开全部 122 项</summary>

**直播与本地礼物 · 17 项**

- 显示直播在线人数
- 本地礼物模式与真实送礼拦截
- 虚拟钻石余额
- 本地财富等级
- 礼物特效本地回放
- DIY换装预览
- 商城皮肤预览
- 本场皮肤库回放
- 按礼物价值降序排列
- 稀有礼物捕获库
- 自定义连发次数与间隔
- 停止连发
- 重置本地贡献与余额
- 本机观众榜与贡献同步
- 入场横幅与大礼播报
- 重放入场横幅
- 礼物诊断日志管理（复制、分享、导出、清空）

**消息与隐私 · 16 项**

- 消息防撤回
- 禁用已读回执
- 已读白名单
- 手动标记已读
- 禁用输入状态上报
- 语音转发
- 保存语音
- 保存消息表情
- 查看消息信息
- 查看群聊附加信息
- 语音与视频来电静音
- 阅后消息存档
- 存档管理
- 自动续火花
- 骰子点数选择
- 猜拳手势选择

**首页与导航 · 15 项**

- 顶栏标签隐藏
- 顶栏标签改名
- 首页标签净化
- 底栏标签隐藏
- 顶部背景透明
- 底部背景透明
- 顶栏透明度（播放与暂停）
- 底栏透明度（播放与暂停）
- 视频控件透明度（播放与暂停）
- 底部导航高度
- 系统导航栏透明
- 隐藏系统导航栏
- 隐藏状态栏
- 个人主页隐藏底部导航
- 首页刷新确认

**媒体工具 · 13 项**

- 视频信息
- 图片信息
- 复制作品文案
- 下载视频
- 下载音乐
- 保存当前图文页
- 选图保存
- 长图查看与保存
- 实况照片保存
- 评论图片保存
- 评论实况与视频保存
- 动态表情保存为GIF
- 头像保存

**设置与维护 · 12 项**

- 模块总开关
- 设置分类与搜索
- 日夜主题
- 液态玻璃外观（实验）
- 屏蔽抖音检测更新
- 查看宿主适配版本
- 重新扫描DEX
- 清除模块缓存
- 恢复默认设置
- 复制安装ID
- GitHub检查与下载更新
- 交流群入口

**画面与信息 · 11 项**

- 完整显示短视频
- 全屏沉浸（Pro）
- 优先高清
- 显示发布时间
- 显示发布地
- 发布时间颜色
- 发布地颜色
- 发布信息字号
- 彩虹文字（Pro）
- 隐藏相关搜索并调整布局
- 相关搜索与合集条背景透明

**控件与手势 · 11 项**

- 视频控件隐藏（含弹幕、关注、唱片等）
- 分享菜单项目隐藏
- 连播快捷按钮显隐
- 侧栏不喜欢按钮与确认
- 悬浮倍速按钮与拖动
- 位置锁定（悬浮倍速）
- 四区域双击动作
- 四区域长按动作
- 双击下载
- 关注确认
- 长按复制简介

**播放与进度 · 10 项**

- 自动连播（视频、图集及直播跳转）
- 播完自动暂停
- 默认播放倍速
- 后台播放
- 定时退出
- 长视频时长提醒
- 进度条时间显示
- 播放时间颜色
- 播放时间字号
- 播放时间纵向位置

**评论互动 · 7 项**

- 隐藏评论点赞
- 点赞前确认
- 隐藏评论踩按钮
- 踩前确认
- 显示具体评论时间
- 自定义评论日期格式
- 评论区快捷设置

**内容过滤 · 5 项**

- 视频类型过滤（直播、图文、广告、长视频、推荐卡片、推荐商家、空文案、AI互动、音乐、全景、购物）
- 文案正则过滤
- 推荐流最低点赞数
- 文章过滤
- 开屏广告过滤

**赞助与授权 · 5 项**

- 爱发电赞助与年费选择
- 凭订单领取激活码
- 激活码激活
- 同步授权与离线使用
- 查看与解绑设备

</details>

## 项目速览

<table>
<tr>
<td width="33%"><strong>沉浸播放</strong><br><br>分别调整顶底菜单与视频控件透明度。</td>
<td width="33%"><strong>内容与操作</strong><br><br>内容过滤、四区域手势及媒体工具。</td>
<td width="33%"><strong>版本与验证</strong><br><br>适配范围与实测边界请查看 RELEASE-3.0.1.md。</td>
</tr>
</table>

### 流程概览

```mermaid
flowchart LR
    S0["核对 Android 与抖音版本"] --> S1
    S1["安装对应模块"] --> S2
    S2["启用作用域并重启抖音"] --> S3
    S3["按需配置并核对效果"]
```

<!-- readme-visuals:overview:end -->

## 重点体验：画面更沉浸，信息更清楚

### 全屏控件半透明沉浸播放

3.0.1 中，全屏沉浸（Pro）使用实时视频氛围背景。主体保持原比例，用当前视频的模糊画面铺满留白。关闭后恢复原背景；完整显示短视频选项保持优先。

顶部菜单、视频控件、底部菜单的透明度分别调节，播放与暂停各有一套设置。**0–100 自由选择：半透明保留必要操作提示，完全透明让画面更干净，暂停时也可以恢复显示。** 状态栏与导航栏另有显示选项，视频保持原始画幅，不强行拉伸横屏内容。

透明不等于禁用点击，也不承诺所有页面和原生控件都隐藏。建议先选半透明，再按习惯微调。[透明度和手势真机界面](GALLERY.md)

### 液态玻璃实验外观

设置页面使用 70% 快照毛玻璃效果。实验玻璃开关默认关闭，用于控制其他已适配控件；关闭后恢复这些控件的原样。照片和视频长按菜单也调整了背景与明暗模式下的文字、图标和倍速显示。

### 彩虹弹幕（Pro）

让文字弹幕呈现彩虹渐变，保留图片表情原样，不把普通菜单一起染色。**未经三维重排的40.7候选真实显示见下图**；已验证的Compose路径、关闭恢复白色及其他待测后端见[验证记录](VALIDATION.md)。

### 视频发布时间与发布地

分别选择显示时间、显示发布地，也可通过 Pro 启用多彩显示。让内容发布信息更直观；**仅显示视频提供的可读取发布地，缺失时不猜测、不推算创作者实时位置**。这不是查看他人当前位置的工具。

![彩虹弹幕与发布时间发布地 · 候选真机原图](screenshots/update-40.7/11-rainbow-time-place.png)

真机截图同时展示半透明控件、彩虹弹幕与视频时间/发布地，来自40.7 / 1.1.0-dy40.6-40.7-api102-rc.3候选。视频与弹幕为第三方公开内容，创作者与本模块无关联。

## 设置更多，查找更直接

设置分为播放控制、播放进度、视频画面与信息、评论区、首页与导航、侧栏与悬浮按钮、内容过滤、手势操作、消息与隐私、更多设置十类。关键词搜索可以缩小选项范围，清空后恢复分类；保留原控件与配置绑定。

浅色与深色统一重绘卡片、输入框、红色开关、复选状态、单选列表和操作按钮。菜单隐藏、四区域手势、透明度及低赞输入窗口同步更新。

## 既有功能与改进

- **默认播放倍速**：跟随抖音，或选择 0.75 / 1 / 1.25 / 1.5 / 2 倍；固定值在新视频首帧应用，保留原生临时倍速。
- **推荐流最低点赞数**：0 表示关闭，仅处理可识别的推荐列表。未知点赞数、直播保留，搜索、收藏与关注不参与。
- **底部导航高度调节**：配合系统安全区域处理，改善底栏、前景控件和进度区域间距；更多机型和页面仍需继续核验。
- **彩虹弹幕**：增加开关与局部文字渐变适配。40.7 候选已见 Compose 文字渐变及关闭恢复白色；图片表情不染色，40.6 和其他后端未全部实测。
- **桌面缓存维护**：重新扫描 DEX、清除 Doula 缓存；完整退出并重启抖音后处理，保留抖音账号、聊天和草稿。


## 保留熟悉的操作，也修复实际问题

沉浸播放、顶/底菜单和视频控件隐藏、播放/暂停六项透明度、四区域双击和长按、11 类视频过滤、文案正则、时间与发布地、消息与评论、媒体工具等继续保留。

此前修复涉及 API 102 加载桥、配置初始化竞态、版本缓存、菜单全隐藏恢复、收藏隐藏、评论与拍摄手势、完成暂停和自动连播、原生进度时间生命周期、消息已读与输入状态接口、媒体保存和存储路径。各项实现与实测范围见 [更新日志](CHANGELOG.md) 和 [验证记录](VALIDATION.md)。

## 安装与使用

需要 Android 13 或更高版本、ARM64 设备，以及支持现代 Xposed API 102 的框架。**Doula 3.0.1 仅适配原版抖音 41.6.0（410601）。**

1. 使用支持现代 Xposed API 102 的框架；环境要求 Android 13+ / ARM64。
2. 核对抖音版本后，安装 3.0.1 发行页的 Doula APK。官方包名 `io.github.jhihhe.doula`，抖音目标包名 `com.ss.android.ugc.aweme`。
3. 在 LSPosed 启用 Doula 并勾选抖音作用域。
4. 强制停止抖音后重新打开，长按视频或照片，在弹出菜单中选择「Doula 设置」；也可使用已配置的模块手势入口。
5. 菜单勾选的是要隐藏的项目，保存后按提示重启。不要清除抖音数据来解决普通加载问题。
6. 无入口或不生效时，按 [反馈教程](BUG-REPORT.md) 提交具体版本、步骤与日志。桌面缓存维护不能修复框架不支持或作用域错误。

旧版下载已下架，历次改动可查看[更新日志](CHANGELOG.md)。Android 11、抖音极速版和 TikTok 不在 3.0.1 的支持范围内。


## 截图、验证与反馈

[新 UI 完整截图集](GALLERY.md) · [3.0.1 功能清单](#功能分布) · [历史功能清单](FEATURES.md) · [验证范围](VALIDATION.md) · [宣传文案](MARKETING.md)

截图集中的 11 张截图均为历史候选真机原图，来自 rc.3 与 test.21 / .23 / .24 / .26 候选，确切版本见截图集。截图里的选项值不代表默认值，不表示 1.1.4 全部验收。旧图和历史说明保留在 [1.0.x 记录](README-1.0.x.md)。

[提交问题](https://github.com/jhihhe/Doula-Douyin-LSPosed/issues)。体验有帮助，欢迎收藏、留言并自愿支持维护；反馈请附具体版本和复现步骤。

Doula 当前界面、兼容层与发布维护者：**@Jhihhe**。[版权与来源声明](NOTICES.md)。仓库用于文档、宣传图、真实截图与发行记录，不公开模块源码、原始输入 APK、私有日志或签名密钥。Doula 与抖音官方无隶属关系。
