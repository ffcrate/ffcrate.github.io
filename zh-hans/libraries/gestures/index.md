# 手势

识别点按、拖动和多点触控手势，组合识别器并处理场景需要的手势阶段。

平台 — macOS → Windows → Web.

识别器处理点按、长按、平移、滑动、捏合和旋转。设置激活阈值并指定哪些阶段发送操作。

让识别器同时工作或争夺输入。自定义手势可以组合指针事件，或使用平移手势各阶段的事件。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

打开 Gestures. 检查指标区域的动作和水平移动限制。

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         height={98.0} padding={14.0} radius={10.0}
                         background_role={ColorRole::AccentSoft}>
            <Text wrap={true} text={label}/>
        </GestureDetector>
    }
}
```

## 使用量

```rust
use ffcrate::{ActionKind, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         class="p-3 bg-accent-soft rounded-lg" height={80.0}>
            <Text text={label}/>
        </GestureDetector>
    }
}
```

## Rust API

### 识别者

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) - 按,锅,捏,转,快速刷和徘徊.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) - 从指针事件识别手势.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) 对激活,速度,方向和指针数的限制.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) 同时或竞争性的承认.

### 阶段和事件

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) 移动,速度,尺度,角度和相位.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) 选定手势和相的分离动作.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) - 订阅指针的原始流.

## 限制

- 要检查动画，请使用传感器设备. 在冲突和旋转时，设置轴限制。
