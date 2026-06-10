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

## iOS + Apple Watch

iOS 和 Apple Watch 版本已独立维护，功能更为完整，详见：

**[scoreboard — iOS + Apple Watch 专项仓库](https://github.com/qq3229311585-jpg/scoreboard)**

iOS + Watch 已具备的能力：

- 完整比赛设置、横竖屏记分、历史记录与对阵统计
- Apple Watch 独立记分（无需手机也可开赛）
- 手机 ↔ 手表三层实时同步（sendMessage / applicationContext / transferUserInfo）
- Watch 端心率记录（HealthKit），赛后在手机上查看心率曲线
- 原生 Haptics 震动反馈
- 数据导出 / 导入 / Mac 同步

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

