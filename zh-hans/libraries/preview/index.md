# 设备预览

在浏览器预览中切换 macOS、Windows、iOS 和 Android 配置，检查布局、输入和安全区。

平台 – Web → macOS,Windows,iOS和Android的剖面图.

Wasm 预览运行场景并在 Canvas 上绘制。选中的配置提供视口和安全区边距。

在浏览器中试用按钮、滚动、文本输入和手势。系统服务与原生渲染需要在目标设备确认。

## 快速开始

Rust wasm32-unknown-unknown · 根源的存储

```sh
./scripts/build-docs.sh
```

在文档服务器上打开 /preview/ 选择场景、个人资料和方向场景区域按所选设备重新计算。

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### 个人资料

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html)平台简介和Canvas自由区.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) - 外观和景观布局.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) 计算工作空间时会考虑安全区域.

### 主持人及事件

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) 安装后效果的绘制和应用.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) 用户和平台事件的转移.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) 更新配置,主题和移动偏好.

## 限制

- Canvas 在所选择的配置文件中的地质中绘制树 FFCrate 系统对话、硬件传感器的行为和系统字体的准确性在目标操作系统中进行检查。
