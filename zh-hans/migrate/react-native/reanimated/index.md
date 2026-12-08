# 反应原生复用 → FFCrate

· 部分报道

11,119 GitHub 星等为2026-12-04. [指标来源](https://github.com/software-mansion/react-native-reanimated) 恒星 恒星列表 恒星列表 恒星列表 恒星列表 恒星列表 恒星列表

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `useSharedValue, useDerivedValue` | 范围值, use_derived, 雇员信息 |
| `useSharedValue, withTiming` | `Transition::new, Animate::Width` |
| `runOnUI, runOnJS, useAnimatedReaction` | `Worklet, StoreSignal, ActionKind` |

## 移植步骤

记录每个 Shared Value 在哪里写入、由谁读取。将时间和弹簧参数移植到 Motion，在线程之间传递拥有所有权的消息。

### 共同价值和被动依赖

另存哪个线程持有该值,谁发布该图像。 UI 中的衍生值可以从图像中重新计算 。

`use_derived.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

**检查修改**

在动画过程中改变源头,比较最终的姿势.

[示例参考](/zh-hans/libraries/hooks/#api)

### Animate a growing bar

The first animation lesson changes width through a shared value. Here the press updates the target width and a transition animates the keyed node to it. Keep the key and retarget during the animation. [Reanimated · Your First Animation](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/your-first-animation/)

```tsx
import { Button, View } from "react-native";
import Animated, { Easing, useSharedValue, withTiming } from "react-native-reanimated";

export function GrowBar() {
  const width = useSharedValue(80);
  const goal = useSharedValue(80);
  function grow() {
    goal.value = Math.min(goal.value + 32, 240);
    width.value = withTiming(goal.value, { duration: 300, easing: Easing.linear });
  }
  return <View style={{ alignItems: "flex-start", gap: 12 }}>
    <Animated.View style={{ width, height: 32, borderRadius: 4, backgroundColor: "steelblue" }} />
    <Button title="Grow" onPress={grow} />
  </View>;
}
```

`animate_width.rs`

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn animate_width(cx: &mut Scope<'_>) -> Node {
    let width = use_state(|| 80.0f32);
    let grow = on_press(|e| width.update(e, |value| (value + 32.0).min(240.0)));
    let timing = Transition::new(Animate::Width, 300).easing(Easing::Linear);
    view! {
        <View class="gap-3 items-start">
            <View key={cx.action("bar")} class="h-8 rounded bg-accent"
                  width={*width.get()} transition={timing}/>
            <Button action={grow} label="Grow"/>
        </View>
    }
}
```

**检查修改**

Press Grow twice before the first animation completes. The bar should grow from its current displayed width and stop at the newest target.

### 工作和结果的回报

在主机中注册一个 Rust 程序。 将自有的有效载荷传递给现场状态 。

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

在UI上,在计算时按下按钮,并检查是否取消.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

中断拖动触发的动画，并向反方向启动。对比切换过程、最终位置以及启用减少动态效果后的行为。

## FFCrate 支持的功能

将 Reanimated Worklet 移植到 Rust，并重建动画所依赖的 Shared Value 关系。FFCrate 使用自己的动画和 Worker API。

[FFCrate 文档](/zh-hans/libraries/animation/) · [主要来源](https://docs.swmansion.com/react-native-reanimated/)
