# GestureDetector

把点按、平移、捏合或其他配置手势的阶段报告给场景。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/gesture-detector/) · [内建实例](/playground/embed/components/gesture-detector/)

## JSX

```rust
use ffcrate::{ActionKind, Gesture, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let offset = use_state(|| 0_f32);
    let drag = on(ActionKind::PanMove, |e| offset.set(e, e.action.delta.x));
    view! { <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} class="p-4 bg-accent-soft">
        <Text text={format!("Shift: {:.0}", offset.get())}/>
    </GestureDetector> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

## 方法

- `Node::gestures`(`Gesture`)——Node::detector的识别手势面具.
- `gesture_config`(`GestureConfig`)——激活条件和组成.
- `on_gesture`(`(Gesture, GesturePhase, u64)`)——特定姿态和阶段的动作.
- `on_pointer`(`u64`)——未处理指针事件的动作.

### 识别

选择表面动作组合. 在示例中，可用的是按压、冲动、两指标大小和长压。 场景会收到与坐标的事件，并在适当的动作中获得速度或规模。

### 波和组成性动作

`GestureConfig` 设置距离，延迟，允许轴范围和竞争识别器的顺序. 记录所需的阶段通过`on_gesture` 传输`on_pointer` ,当需要识别器在指标的原始阶段。

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
