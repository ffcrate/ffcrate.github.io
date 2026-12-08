# 将首屏导出为 HTML

将同一个 Rust 场景渲染成 HTML，再与浏览器中的交互会话比较。

[核查和船舶概览](/zh-hans/guides/ship/index.md)

## 导出初始视图 {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

打开 `target/night-signal-web/index.html`。导出的页面显示桌面首屏，封面放在 `media/` 中。要体验搜索和播放，请打开浏览器中的课程示例，它在 Wasm 中运行 Rust 场景，并用 Web Audio 播放。[实况 Night Signal](/zh-hans/guides/start/playback/#preview)

## 将共享场景渲染出来 {#scene}

`Dom::new` 接收原生宿主使用的同一棵节点树。导出的 HTML 已包含标题、有名称的输入框、图片和按钮。启动交互会话后，宿主收到操作时会重新计算场景。

```rust src/html.rs
let scene = NightSignal::new(Lesson::Playback, "media");
let mut model = Model::default();
let view = View {
    window: 1,
    route: "/".into(),
};
model.publish_viewport(
    view.window,
    ViewportSample::new(
        Dimensions::new(Extent::new(870.0, 670.0), 1.0),
        Orientation::default(),
    ),
);
let document = Dom::new(&scene.view(&model, &view));
```

## 与交互版对比 {#hydrate}

在交互示例中搜索 `glass` 并播放一个混音。Rust 场景处理搜索词和导航。浏览器响应按下操作并开始播放。

交互式 DOM 应用在生成 HTML 和水合时应使用相同的初始数据、路由和键。打开 Web Storybook，可以查看带预渲染页面和 Service Worker 的 DOM 宿主。[网络和静态导出](/zh-hans/guides/web/) · [Web Storybook](/playground/)
