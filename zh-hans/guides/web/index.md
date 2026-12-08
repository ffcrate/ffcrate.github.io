# 网络和静态导出

在服务器或构建时生成 HTML，需要处理输入时再接入浏览器会话。

## 选择 HTML、DOM 或 Canvas {#rendering}

| 目标 | API 或主机 | 读者看到什么 |
| --- | --- | --- |
| 服务端 HTML 或静态导出 | `Dom::new` 和 `Dom::html` | 已渲染首屏的 HTML |
| 交互式 Web 应用 | `Session`、Wasm 和浏览器适配器 | DOM 更新、输入与浏览器导航 |
| 设备和组件预览 | `ffcrate-preview` 及其 Canvas 适配器 | 在所选视口和安全区域中运行的场景 |

Night Signal 将首屏和封面写入文件。Web Storybook 会附加 Wasm 会话，在 SPA 模式下也可以从空根节点开始渲染。[将首屏导出为 HTML](/zh-hans/guides/ship/web-host/)

## 运行网络 Storybook {#storybook}

在 SDK 仓库中通过 POSIX Shell 运行命令，构建并提供默认的发布版导出。[Rust WebAssembly 目标](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)

```sh
rustup target add wasm32-unknown-unknown
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

打开 Navigation 示例，输入草稿，进入详情页后按浏览器返回键。草稿应仍在。打开 SPA 入口，可以看到同一应用从客户端渲染开始。使用自定义构建配置时，请替换可执行文件和输出目录。[Navigation 示例](http://127.0.0.1:4387/navigation/) · [SPA 入口](http://127.0.0.1:4387/?render=spa) · [网页模块](/zh-hans/libraries/web/)

## Rebuild and reload during development {#live-reload}

From the SDK root, start the debug development server.

```sh
cargo run --locked --offline -p ffcrate-web-storybook -- dev 127.0.0.1:0
```

Open the address printed by the server. Port `0` picks a free port, so another worktree can run the same command concurrently. To open Storybook from another device on your network, supply the development machine's LAN address and a port, and open the printed URL on that device.

If your Rust toolchain has no bundled WebAssembly linker, set `CARGO_TARGET_WASM32_UNKNOWN_UNKNOWN_LINKER` to the absolute path of an installed `wasm-ld` before starting the server.

The server watches scene, SDK and asset sources and publishes a complete build after a successful export. The browser reloads its current URL, which starts a new Wasm session. If a build fails, the page keeps the last successful export and shows a notice while the compiler errors stay in the terminal. The development page skips service-worker registration. Use the release export to exercise offline installation.

## 保持第一个变数一致 {#hydration}

使用 SSR 时，生成首屏 HTML 所用的路由、主题、模型数据和节点键应与浏览器水合读取的一致。仅在浏览器运行的 Effect 要等挂载完成。为每个服务端请求单独创建状态，不要把含私密数据的响应放进 Service Worker 的公共缓存。

## 检查离线部署 {#offline}

通过 HTTPS 在配置的基础路径部署应用。Wasm 使用 `application/wasm`。打开页面，等 Service Worker 接管后断开网络，再重新加载一条公开路由。恢复连接，部署新构建并确认新资源已加载。Worker 只控制作用域内的 URL，所以要在实际部署路径上复测。[Service Worker 作用域](https://web.dev/learn/pwa/service-workers#scope)

## 移动到本地主机 {#mobile}

用原生 Storybook 检查权限、软键盘和屏幕阅读器操作。手机预览适合查看布局和安全区，设备或模拟器才会运行平台集成代码。[移动宿主课程](/zh-hans/guides/ship/mobile-host/)
