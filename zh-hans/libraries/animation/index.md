# 动画

通过共用的时长和缓动设置，为属性变化和按下反馈添加动画。

平台 — macOS → Windows → Web.

`Transition` 设置属性、时长和缓动曲线。原生渲染器绘制时计算当前值，DOM 渲染器使用 CSS 过渡。

过渡遵循减少动态效果设置。要播放设计资源，加载 Lottie 或 dotLottie 并在场景里绘制帧。[迁移 Lottie](/zh-hans/migrate/react-native/lottie/)

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在 Controls 中，按一下 Advance 并启动 Loading effect. 在 Native Storybook 中，左侧板的宽度也被动画。

## JSX

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={8.0}>
            <Spacer key={31} width={width} height={22.0} class="bg-accent rounded-lg"
                    transition={motion}/>
            <Button key={toggle} action={toggle} label="Change width"/>
        </Column>
    }
}
```

## Rust API

### 过渡

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) 指定以毫秒计的属性和持续时间。
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) - 可用的动画属性.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) - 内插曲线形状.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) - 切换到节点.

### 互动反应

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) 添加对媒体的视觉响应.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) - 包括预期效应.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) - 向本地的渲染者通报移动的偏好.

## 限制

- 混合使用，当同一个节点获得新属性值时。 原始 Canvas 和 DOM 考虑到减少运动的偏好。
