# 制定并核实更改

在 Storybook 中展示变更，测试场景，并运行受影响的宿主。

## 在 Storybook 示例中复现 {#story}

示例应使用和应用相同的组件及回调。为空列表或请求失败等状态准备本地测试数据。如果行为依赖平台 API，请放进原生示例，在浏览器中检查共享布局。[Storybook](/zh-hans/libraries/storybook/)

## 选择能发现回归的测试 {#tests}

没有界面的规则用 Rust 测试。用 Testkit 按已知的视口尺寸挂载场景，再发送所需的操作。系统键盘、对话框和权限提示则需要在目标平台上验证。

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

Night Signal 的测试确认返回时保留搜索词，延迟的播放响应不会改掉已经选中的新曲目。[UI 测试课程](/zh-hans/guides/ship/verify/)

## 视察发展建设 {#debug}

在 DevTools 中检查已挂载节点、Hook 状态槽和近期操作。支持 Fast Refresh 的宿主可以在运行中的进程里重新加载兼容场景。如果重载后状态重置，请检查场景 ABI 和节点键、槽键是否改变。[DevTools](/zh-hans/libraries/devtools/) · [Fast Refresh](/zh-hans/libraries/fast-refresh/)

## 重建文件和发布目标 {#docs}

更新 API 时同步更新示例。课程代码片段来自链接的 Rust 文件。重建站点，试用预览、链接和复制按钮。发布前用预期特性构建并启动最终的可执行文件。[Rust API](/zh-hans/api/) · [发行指南](/zh-hans/guides/delivery/)
