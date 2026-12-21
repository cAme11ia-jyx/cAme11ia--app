# 大医精诚 · 课程表（正式版）

右江民族医学院学生的原生 Android 课表应用。  
采用 **Kotlin + Jetpack Compose（Material 3）** 开发，直连学校乘方教务系统，课表、成绩、考试、结课评价都在一个 App 里完成。

## 当前正式版

| 项目 | 内容 |
| --- | --- |
| 版本 | **v1.0.7 / versionCode 81** |
| 包名 | `app.yike.timetable` |
| 更新通道 | `update.json`（本仓库） |
| 系统要求 | Android 8.0+（minSdk 26） |

## 下载与更新

- **最新正式版 APK**：[下载 v1.0.7](https://raw.githubusercontent.com/cAme11ia-jyx/dayi-jingcheng/main/yike-1.0.7.apk)
- **Release 页面**：[查看全部正式版发布](https://github.com/cAme11ia-jyx/dayi-jingcheng/releases)
- **App 内更新**：在「我的 → 版本更新」中检查更新。正式版只读取本仓库的 [`update.json`](https://raw.githubusercontent.com/cAme11ia-jyx/dayi-jingcheng/main/update.json)。
- **小体量增量更新**：支持 YKD1 差量补丁。App 会优先生成/下载补丁并与已安装旧包在本地拼回完整 APK，校验大小与 SHA-256；校验不通过或基线不匹配时自动回退完整包下载。
- **公开直链**：不设提取码、不需要登录，任何拿到地址的人都可以下载。

### 更新清单

- [`update.json`](update.json) —— 正式版专用清单
- 当前版本：`v1.0.7`，完整包 `yike-1.0.7.apk`
- 增量补丁：`yike-1.0.7-from-80.patch`（约 1.6 MB，节省约 76.3%）

> 说明：为兼容尚未升级的旧版体验版（vc96 及以前），本仓库根目录暂时保留一份 `experience.json` 作为**升级转发入口**，内容直接指向体验版仓库的 1.1.0 安装包，仅用于让旧体验版完成一次性升级。体验版的 APK、补丁、Release 与后续更新都已迁移到 [dayi-jingcheng-experience](https://github.com/cAme11ia-jyx/dayi-jingcheng-experience)，本仓库不再发布体验版文件。

## 功能特性

- **课表同步**：登录学校乘方教务，一键同步整学期课表、上课时间与教室
- **一周课表 / 近期课程**：支持简洁课表与一屏课表，按周切换、查看当前周
- **成绩查询**：按学期查看成绩与绩点
- **考试安排**：按学期分组展示考试时间、地点与座号
- **结课评价**：按学期折叠查看课程评价
- **外观设置**：浅色 / 深夜 / 自动分段控件，跟随系统或手动切换
- **我的页面**：统一卡片规范、紧凑关于卡片与隐私说明折叠展示
- **应用内更新**：检查、下载并拉起系统安装器，支持增量更新与 SHA-256 校验

## 隐私与安全

- 课表、成绩、考试与评价缓存**只保存在本机**，账号密码加密存储在本机
- 直接连接学校教务系统，**不经过任何第三方服务器**
- 只读取你自己的教务数据，不修改成绩、不代抢课
- 不收集、不上传任何个人信息

## 相关仓库

- **正式版仓库**（本仓库）：[cAme11ia-jyx/dayi-jingcheng](https://github.com/cAme11ia-jyx/dayi-jingcheng)
- **体验版仓库**：[cAme11ia-jyx/dayi-jingcheng-experience](https://github.com/cAme11ia-jyx/dayi-jingcheng-experience) —— 抢先体验版与旧版 WebView 个性化版迁移入口

## 说明

本项目为个人自制并面向右江民族医学院同学公开分发的课表工具，与学校官方无关。正式版更新节奏为：先在体验版仓库测试，确认无误后再同步到本仓库。