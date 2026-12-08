# 运行第一个窗口

打开 Night Signal，看看 Rust 场景如何为原生窗口提供内容。

[快速启动概览](/zh-hans/guides/start/index.md)

## 运行本课示例 {#run}

使用稳定版 Rust，在 FFCrate 仓库根目录运行命令。在 macOS 上安装 Xcode 命令行工具。在 Windows 上安装 Rust 的 MSVC 工具链和 C++ 构建工具。[安装 Rust](https://www.rust-lang.org/tools/install)

```sh
cargo run --locked --offline -p ffcrate-night-signal -- first-window
```

窗口会显示 Relay at Dusk，旁边是一张射电望远镜的照片。缩窄窗口，直到照片移到标题上方。`--` 后的参数用于选中本课示例。

## 将场景连接到窗口 {#entry}

`Application` 启动原生宿主并加载场景。`WindowSpec` 设置窗口的初始尺寸和标题。宿主处理事件时，会把待渲染的窗口和路由传给 `Scene::view`。

```rust src/main.rs
fn start(lesson: Lesson, path: &str) -> Result<(), String> {
    let scene = NightSignal::new(lesson, path).poll_on_native();
    Application::new(scene)
        .task(POLL_PLAYHEAD, || {
            std::thread::sleep(Duration::from_millis(330));
            Ok(String::new())
        })
        .run(WindowSpec::new("Night Signal", "/", 870, 670))
}
```

## 设置滚动区域的大小 {#tree}

在 `artwork.rs` 中，页眉、滚动区域和可选的播放器纵向排列。滚动区域通过 `flex(1.0)` 占据剩余高度。曲库变长时，卡片在区域内滚动，播放器仍显示在下方。

```rust src/artwork.rs
pub(crate) fn shell(
    lesson: Lesson,
    route: &str,
    page: Node,
    dock: Option<Node>,
    wide: bool,
) -> Node {
    let bottom = (!wide && lesson >= Lesson::Navigation)
        .then(|| crate::panel::bottom_navigation(route, lesson));
    view! {
        <View class="flex-1" theme={Theme::Dark} background={PAGE}>
            {header(lesson, route, wide)}
            <ScrollView class="flex-1" key={if route == "discover" { 10 } else { 11 }} padding_xy={(16.0, 10.0)}>
                {page}
            </ScrollView>
            <View padding_xy={(if wide { 14.0 } else { 12.0 }, 6.0)} gap={7.0}>
                {dock}
                {bottom}
            </View>
        </View>
    }
}
```

将滚动区域的边缘内边距从 `16.0` 改为 `24.0`，然后重新运行。推荐卡片的两边会向内收，页眉的位置保持不变。

## 创建独立项目 {#own-project}

需要独立应用时，运行项目生成器。它会创建应用和 Storybook，两者共用一个本地 UI 库。你可以继续在 Night Signal 示例中学习。

```sh
tools/agent/ffcrate-agent new listening-app --directory ../listening-app
cd ../listening-app
cargo run --locked --offline
```

在 PowerShell 中，用 `python tools/agent/ffcrate-agent new listening-app --directory ../listening-app` 调用生成器。[项目结构](/zh-hans/guides/project-structure/)
