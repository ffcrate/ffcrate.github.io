# 检查手机布局和原生输入

先在浏览器中体验迷你播放器，再到原生 Storybook 检查系统键盘和导航。

[核查和船舶概览](/zh-hans/guides/ship/index.md)

## 检查紧凑的布局 {#preview}

在完成的示例中切换 iOS 和 Android 配置。播放混音、滚动曲库并打开 Glass Tide。封面在文字上方，曲库使用行布局，播放器留在滚动区域下方。[Night Signal 预览](/zh-hans/guides/start/playback/#preview)

## 启动本地 Storybook {#native}

在 macOS 上安装 Xcode 和模拟器架构对应的 Rust 目标。启动模拟器，用 `xcrun simctl list devices booted` 确认它正在运行。[在模拟器中运行](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device)

```sh
ios_app=$(./scripts/build-mobile-storybook.sh ios)
xcrun simctl install booted "$ios_app"
xcrun simctl launch --terminate-running-process booted local.factory.ffcrate.storybook
```

为 Android 安装 JDK、SDK 平台、构建工具和 NDK 27.1.12297006。设置 `ANDROID_SDK_ROOT`。如果 NDK 位于自定义目录，再设置 `ANDROID_NDK_HOME`。用 `adb devices` 找到模拟器序列号，替换下方的 `ANDROID_SERIAL`。使用 Intel 模拟器时，在构建前设置 `FFCRATE_ANDROID_ABI=x86_64`。[Android 调试桥](https://developer.android.com/tools/adb)

```sh
android_apk=$(./scripts/build-mobile-storybook.sh android)
adb -s ANDROID_SERIAL install -r "$android_apk"
adb -s ANDROID_SERIAL shell am start -W -n local.factory.ffcrate.storybook/dev.ffcrate.MobileActivity
```

Night Signal 提供桌面入口。要在手机上验证，请在原生 Storybook 打开 `Navigation` 测试系统返回操作，或打开 `Chat composer` 测试焦点和软键盘。[移动主机指南](/zh-hans/guides/web/#mobile)

## 检查系统交互 {#check}

在 `Chat composer` 中聚焦底部输入框，在键盘打开时旋转设备，确认仍能看见正在输入的文字。在 Android 上按返回键，观察键盘如何关闭。如果移植 Night Signal 本身，还要检查安全区域、音频中断和系统屏幕阅读器。
