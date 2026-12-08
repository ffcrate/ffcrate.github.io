# 动议 FFCrate

· 部分报道

36,057 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/motiondivision/motion) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | 现场、英雄、稳定钥匙 |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## 移植步骤

单独的手势,过渡,布局和存在. 将属性转移至 Motion/Pose/Timing,共享布局到英雄,挂载/卸载到生命周期动画.

### 动画、变体和过渡

写下您的初始和最终姿态, 持续时间和放松。 当您改变目标时, 请从当前位置测量您的移动 。

`animation.rs`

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

**检查修改**

中断中间的过渡并更改目标.

[示例参考](/zh-hans/libraries/animation/)

### 动画和共享布局

与地层生命周期的连结护理,以及稳定身份的常见对象. 失踪动画需要你为过渡保持结.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**检查修改**

关闭并立即打开层,检查缺少不必要的安装.

[示例参考](/zh-hans/libraries/layers/)

### 拖动、移动值和缩小运动

在手势中,描述限制和滚动的拥有者,在动画,插图和停止中,考虑系统对移动的偏好.

`gesture_detector.rs`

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

**检查修改**

缓慢拉向对角,取消并用减速运动重复.

[示例参考](/zh-hans/components/gesture-detector/)

## 验证结果

请检查access-date=中的日期值 (帮助) 过渡中反向,路线变更时完成并减少运动.

## FFCrate 支持的功能

发动机需要人工转移计时,测量和运动瓦卢埃.

[FFCrate 文档](/zh-hans/libraries/animation/) · [主要来源](https://motion.dev/docs/react-layout-animations)
