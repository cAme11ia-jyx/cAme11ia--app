# 大医精诚 · 更新源

右江民族医学院「大医精诚」课表 App（原生 Android 版）的发布仓库。

当前版本：**1.0.6 / versionCode 80**（Kotlin + Jetpack Compose）

## 下载与更新

- **`update.json`** —— App「检查更新」读取的清单：[查看清单](update.json) · [直链](https://raw.githubusercontent.com/cAme11ia-jyx/cAme11ia--app/main/update.json)
- **最新版本**：`v1.0.6` —— [Release 页面](https://github.com/cAme11ia-jyx/cAme11ia--app/releases/tag/v1.0.6) · [下载 APK](https://github.com/cAme11ia-jyx/cAme11ia--app/releases/download/v1.0.6/yike-1.0.6.apk)
- **增量更新**：从上一版升级时 App 会优先下载差量补丁（如 `yike-1.0.6-from-79.patch`，约 1.5 MB，节省约 76%），在本地与已安装的旧包拼回完整 APK 并做 SHA-256 校验；校验不通过或不适用时自动回退完整包下载。
- 作者版 App 内置本仓库的 `update.json` 地址，在 App 内点「检查更新」即可下载并覆盖安装。
- 这是一条**公开直链**：不设提取码、不需要登录，任何拿到地址的人都能下载。

### 体验版

- **`experience.json`** —— 体验版 App「检查更新」读取的清单：[查看清单](experience.json) · [直链](https://raw.githubusercontent.com/cAme11ia-jyx/cAme11ia--app/main/experience.json)
- **当前体验版**：`1.0.7`（versionCode 94，包名 `app.yike.timetable.personal`，应用名「大医精诚·体验版」，图标底色与正式版一致，可与正式版同时安装）—— [下载体验版 APK](https://raw.githubusercontent.com/cAme11ia-jyx/cAme11ia--app/main/yike-experience-1.0.7.apk)
- **旧 WebView 个性化版升级**：已安装的旧个性化版可直接在 App 内「检查更新」，会读取旧清单 `cAme11ia-personal-cdn/personal.json`（versionCode 已提到 94）并覆盖安装为本体验版；升级后由本仓库 `experience.json` 接管后续更新。
- 后续更新先发布到体验版，测试通过后再同步正式版与 `update.json`。

## 功能特性

- 原生 Kotlin + Jetpack Compose 重写，体积小、启动快
- 直连学校乘方教务：一键同步课表、成绩、考试安排、结课评价
- 课表一屏展示，左侧节次含开始 / 结束时间；今日课程卡片与 7 天「近期课程」
- 成绩 / 考试安排 / 结课评价均按学期分组，可折叠展开
- 支持课程详情查看、结课评价问卷提交、课表导出到系统日历
- 界面：参考 Material 3 / Now in Android 的中性色设计——灰白底、纯白卡片、细描边、单一橙色强调，支持浅色 / 深色 / 跟随系统
- 应用内检查更新，支持增量补丁与完整包两种方式

## 版本记录

- **1.0.7**（体验版 vc94）：体验版应用图标底色改为与正式版一致的校徽绿；App 内去掉「原生版」字样；延续 1.0.6 简洁界面。正式版尚未同步。
- **1.0.6**（正式版 vc80 / 体验版 vc93）：界面配色整体简化，移除渐变、光晕与液态玻璃高光；今日卡片、课程色块、底部导航栏改为纯色扁平风格，课程色板改为柔和低饱和配色；App 内移除「原生版」字样；恢复个性化的体验版通道（独立包名与 `experience.json`），后续更新先发体验版；旧 WebView 个性化版可在 App 内直接升级到体验版。
- **1.0.5**（vc79）：修复「近期」课程卡片错位——老师姓名较长时挤压标题导致卡片异常拉高；老师标签限定最大宽度并单行省略。
- **1.0.4**（vc78）：增量更新改用滚动校验（rsync 式）操作流补丁，只下载真正变化的内容；从 1.0.3 升级约 1.5 MB，节省约 76%；补丁与拼装结果双重 SHA-256 校验。
- **1.0.3**（vc77）：「考试安排」「结课评价」按学期分组并支持折叠展开，与成绩查询界面保持一致。
- **1.0.2**（vc76）：课表左侧节次恢复显示开始 + 结束时间；首次引入增量更新。
- **1.0.1**（vc75）：课表页压缩为一屏展示，自适应行高，移除图例。
- **1.0.0**（vc74，原生版）：Compose 原生重写；C5GAME 风格界面 + 无边框悬浮胶囊 dock；校徽图标；「我的」页精简；深夜模式（浅色 / 深夜 / 自动）；修复周次与上课时间。
- **1.6.4 及更早**：WebView 版本，安装包已归档在 Releases。