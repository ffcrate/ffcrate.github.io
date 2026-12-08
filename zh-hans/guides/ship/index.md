# 测试并发布 Night Signal

运行界面测试、构建桌面可执行文件，并将首屏导出为 HTML。

## 经验教训

1. [测试搜索、导航和播放](/zh-hans/guides/ship/verify/index.md)

   先用 Testkit 运行场景，然后在应用中检查声音和键盘输入。

2. [构建桌面发布版](/zh-hans/guides/ship/desktop-release/index.md)

   构建包含封面和音频的 Night Signal，再检查发布目标的依赖。

3. [将首屏导出为 HTML](/zh-hans/guides/ship/web-host/index.md)

   将同一个 Rust 场景渲染成 HTML，再与浏览器中的交互会话比较。

4. [检查手机布局和原生输入](/zh-hans/guides/ship/mobile-host/index.md)

   先在浏览器中体验迷你播放器，再到原生 Storybook 检查系统键盘和导航。

## 从完成的示例开始 {#starting-point}

使用仓库中的 `playback` 阶段。它包含完整应用，可以跳过前面的课程，直接从这里开始。[构建 Night Signal](/zh-hans/guides/start/)

## 每课检查什么 {#host}

先运行行为测试。桌面课程会构建包含音频和封面的可执行文件。Web 课程会把初始场景导出为 HTML。在移动设备上，比较手机预览和原生 Storybook 的系统输入。

## 在发布目标上测试 {#boundary}

无头测试覆盖搜索和返回导航。发布前，用实际目标和特性配置检查依赖图，然后在已安装的应用中测试播放和键盘焦点。
