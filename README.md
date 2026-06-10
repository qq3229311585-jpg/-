# 记分器

一个面向日常比赛场景的极简记分牌应用，支持快速开局、即时记分、历史记录查看、对阵统计与数据导出，适合自用、朋友对打、小型活动和临时裁判场景。

## 项目特点

- 极简双边记分界面，适合横屏展示
- 支持羽毛球、乒乓球、网球、篮球
- 自动记录比赛历史、局分和逐分数据
- 提供对阵统计，方便回看双方交手情况
- 支持导出比赛数据，便于备份和分享
- 多端覆盖：Mac、Web、iOS + Apple Watch

## 支持的运动

- 羽毛球
- 乒乓球
- 网球
- 篮球

## 下载

当前版本资源请前往 Releases 页面获取：

- [Releases](https://github.com/qq3229311585-jpg/scoreboard-web/releases)

当前已发布内容包括：

- Mac 安装包（Apple Silicon）
- Android APK 测试包

## Mac 安装说明

适用环境：

- Apple Silicon Mac（M 系列芯片）
- macOS

安装方式：

1. 从 Releases 页面下载 `.dmg`
2. 打开后将 `记分器` 拖入 `Applications`
3. 如果首次打开遇到系统安全提示，请在系统设置中手动允许

## iOS 版本演进

iOS 端从最初的 Xcode 源码测试版，逐步成长为完整的 iOS + Apple Watch 双端应用，现已独立维护。

### v1：Xcode 源码测试版（起点）

最早的 iOS 版本以 Xcode 工程源码形式提供，适合自用测试：

- 工程位置：`计分器/iOS工程/`
- 打开方式：使用 Xcode 打开 `App.xcodeproj`
- 安装方式：连接自己的 iPhone，使用个人 Apple ID 签名后直接运行到真机

当时已具备：

- 基础比赛设置与横竖屏记分
- 历史记录、对阵统计、详情查看
- 原生 Haptics 震动反馈
- 侧滑返回与按钮返回的兼容方案

### v2：当前版本 — iOS + Apple Watch 完整版

iOS 和 Apple Watch 版本已独立维护，功能大幅扩展，详见：

**[scoreboard — iOS + Apple Watch 专项仓库](https://github.com/qq3229311585-jpg/scoreboard)**

在 v1 基础上新增：

- Apple Watch 独立记分（无需手机也可完整开赛、记分、结束）
- 手机 ↔ 手表三层实时同步（sendMessage / applicationContext / transferUserInfo）
- Watch 端心率记录（HealthKit），赛后在手机上查看心率曲线和逐分事件流
- 数据导出 / 导入 / Mac 同步
- 提前结束比赛逻辑（当前局领先方自动记为本局胜者）

## 当前版本方向

项目目前仍处于持续打磨阶段，重点关注：

- 记分体验是否足够直接顺手
- 历史记录与对阵统计是否清晰易读
- 安卓端适配是否稳定
- 导出、分享、返回逻辑等细节是否足够完善

## 后续计划

- 继续优化 Android 页面适配
- 完善比赛历史与对阵详情展示
- 补强更多正式发布说明与版本管理
- 持续修整交互细节与视觉表现

