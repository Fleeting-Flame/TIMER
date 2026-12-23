# Timer / 倒计时

一款横屏极简暗黑风全屏倒计时安卓应用，最大支持 **23:59:59**。  
界面采用纯黑背景、顶部 `THE GREAT STILL` 标题与两侧霓虹大脑图标、超大白色倒计时数字，适合专注、冥想、学习或会议计时。

A minimalist dark full-screen landscape countdown timer for Android, max duration **23:59:59**.  
Featuring a pure black background, a `THE GREAT STILL` header flanked by neon brain icons, and extra-large white countdown digits—ideal for focus, meditation, study, or meeting timers.

---

## 中文说明

### 功能特点
- 强制横屏全屏、纯黑背景，界面简洁无多余按钮
- 顶部显示 `THE GREAT STILL` 与两侧霓虹大脑图标
- 超大白色数字倒计时，自动适配屏幕宽度
- 最大倒计时时长：`23:59:59`
- 倒计时期间保持屏幕常亮
- 倒计时结束提示“时间到”

### 操作方式
- **轻点屏幕中央数字**：开始 / 暂停倒计时
- **长按屏幕中央数字**（需先暂停）：弹出设置框
  - 分别输入 `时(0-23)`、`分(0-59)`、`秒(0-59)`
  - 点击 **确定** 应用新时长
  - 点击 **重置 23:59:59** 一键设为最大时长
- 倒计时到 `00:00:00` 时自动停止并提示

### 下载与安装（通过 GitHub Actions）
1. 打开仓库顶部的 **Actions** 标签页
2. 点击最新一次绿色成功的构建记录
3. 页面底部找到 **Artifacts** → 点击 **GreatStillTimer-APK** 下载压缩包
4. 在手机文件管理器中解压，得到 `GreatStillTimer.apk`
5. 点击安装；如系统提示未知来源，请允许浏览器/文件管理器安装

### 默认参数
- 默认显示时间：`02:54:50`
- 最低系统版本：Android 5.0 (API 21)
- 目标 SDK：API 33

---

## English Guide

### Features
- Forced landscape full-screen with a pure black background and clean UI
- Top title `THE GREAT STILL` flanked by neon brain icons
- Extra-large white countdown digits, auto-fit to screen width
- Max countdown duration: `23:59:59`
- Keeps screen on while running
- Shows a "时间到 / Time's up" toast when finished

### Controls
- **Tap the center digits**: Start / Pause countdown
- **Long-press the center digits** (while paused): Open time settings
  - Enter Hours `(0-23)`, Minutes `(0-59)`, Seconds `(0-59)`
  - Tap **确定 / OK** to apply
  - Tap **重置 23:59:59** to reset to max duration
- Automatically stops at `00:00:00` with a notification toast

### Download & Install (via GitHub Actions)
1. Go to the **Actions** tab of this repository
2. Open the latest successful (green) workflow run
3. Scroll to **Artifacts** at the bottom → download **GreatStillTimer-APK**
4. Unzip it on your phone to get `GreatStillTimer.apk`
5. Tap to install; allow "Install unknown apps" if prompted

### Defaults
- Initial display time: `02:54:50`
- Min SDK: Android 5.0 (API 21)
- Target SDK: API 33

---

## Build / 构建

Pushing to `main` or manually running the workflow triggers `.github/workflows/build.yml` to compile and sign the APK automatically.  
推送代码到 `main` 或手动运行工作流，即可通过 `.github/workflows/build.yml` 自动编译并签名生成 APK。
