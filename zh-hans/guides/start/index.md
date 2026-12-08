# 构建 Night Signal

做一个音乐应用，支持搜索曲库、收藏混音，切换页面时也能继续播放。

## 经验教训

1. [运行第一个窗口](/zh-hans/guides/start/first-window/index.md)

   打开 Night Signal，看看 Rust 场景如何为原生窗口提供内容。

2. [用混音记录构建卡片](/zh-hans/guides/start/components/index.md)

   从同一条曲库记录读取混音标题、封面和卡片键，让封面适应宽窄不同的窗口。

3. [按氛围筛选混音](/zh-hans/guides/start/actions/index.md)

   通过自定义按钮把选中的氛围传给场景，只显示符合条件的混音。

4. [为曲库添加搜索](/zh-hans/guides/start/search/index.md)

   把搜索词保存在页面状态中，同时按搜索词和氛围筛选。

5. [打开混音，再返回搜索结果](/zh-hans/guides/start/navigation/index.md)

   用导航栈保存页面状态，用混音 ID 标记已收藏的混音。

6. [切换页面时继续播放](/zh-hans/guides/start/playback/index.md)

   通过宿主控制音频播放器，显示播放位置，在上方的页面切换时保持播放器挂载。

## 试用完成的应用 {#result}

选择 `Listen now` 播放 Relay at Dusk。播放期间，选择 `Unwind`，打开 Glass Tide 并选择 `Save`。在 `Saved` 中可以找到 Glass Tide，此时 Relay at Dusk 仍在播放。在手机预览中向上拖动迷你播放器，即可展开进度条和播放控件。

## 如何学习本课程 {#how-to-follow}

从第一课开始。`examples/night-signal` 中的示例可以独立运行各个阶段。用 `ffcrate::view!` 编写界面，用 Rust 处理应用状态、操作和发给宿主的请求。示例包含三段音频及其封面。

每个阶段都可以在浏览器里试用。若要在本机运行，请安装 Rust 和 macOS 或 Windows 的原生构建工具。[安装 Rust](https://www.rust-lang.org/tools/install)

## 完成课程后 {#next}

运行键盘和无障碍测试，构建桌面应用，再导出可通过 HTTP 提供的页面。[测试并发布 Night Signal](/zh-hans/guides/ship/)

在 Field Notes 中练习下载文件、关闭应用后恢复草稿，以及处理用户拒绝授权的情况。[构建 Field Notes](/zh-hans/guides/field-notes/)
