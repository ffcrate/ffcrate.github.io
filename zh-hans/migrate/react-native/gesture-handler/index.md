# 反射原生手势 ^ FFCrate

· 部分报道

6,810 GitHub星等为2026-12-04. [指标来源](https://github.com/software-mansion/react-native-gesture-handler).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Gesture.Pan, activeOffsetX/Y, failOffsetX/Y` | `GestureDetector, GestureConfig` |
| `Gesture.Tap, LongPress, onFinalize` | 泛/塔普/长篇新闻与行动Kind |
| `Simultaneous, Race, Exclusive, Manual` | 手腕配置规则和定制机器 |

## 移植步骤

删除 GestureConfig 中的识别器,明确设置轴,允许边界,多触控,优先级和活动级。对于手动手势,将机器装配在指针事件上方。

### Drag along one axis

Port the Pan gesture using the official range and translation rules. Set an X activation range, a Y failure range and one pointer. Apply total translation to the position saved at the previous successful drop. [Gesture Handler 2.x · Pan gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/2.x/gestures/pan-gesture/)

```tsx
import { Gesture, GestureDetector, GestureHandlerRootView } from "react-native-gesture-handler";
import Animated, { useAnimatedStyle, useSharedValue } from "react-native-reanimated";

export function DragCard() {
  const x = useSharedValue(0);
  const origin = useSharedValue(0);
  const pan = Gesture.Pan()
    .activeOffsetX([-12, 12])
    .failOffsetY([-10, 10])
    .maxPointers(1)
    .onUpdate(event => { x.value = origin.value + event.translationX; })
    .onFinalize((event, success) => {
      if (success) origin.value += event.translationX;
      x.value = origin.value;
    });
  const position = useAnimatedStyle(() => ({ transform: [{ translateX: x.value }] }));

  return <GestureHandlerRootView style={{ flex: 1 }}>
    <GestureDetector gesture={pan}>
      <Animated.View style={[{ width: 64, height: 64, backgroundColor: "steelblue" }, position]} />
    </GestureDetector>
  </GestureHandlerRootView>;
}
```

`drag_horizontal.rs`

```rust
use ffcrate::{ActionKind::*, Gesture, Node, component, gesture_config, hooks::Scope, view};

#[component]
fn drag_horizontal(cx: &mut Scope<'_>) -> Node {
    let origin = use_state(|| 0.0f32);
    let offset = use_state(|| 0.0f32);
    let pan = on([PanMove, PanEnd, Cancel], |e| {
        let committed = *origin.get();
        let x = if e.action.kind == Cancel {
            committed
        } else {
            committed + e.action.delta.x
        };
        offset.set(e, x);
        if e.action.kind == PanEnd {
            origin.set(e, x);
        }
    });
    let config = gesture_config!(pan_activation_x: [-12.0, 12.0], pan_failure_y: [-10.0, 10.0], max_pointers: 1);
    view! {
        <GestureDetector action={pan} gestures={Gesture::PAN} gesture_config={config}
            translate={(*offset.get(), 0.0)} class="w-16 h-16 bg-blue-500"/>
    }
}
```

**检查修改**

Move 8 points horizontally, then past 12. Try moving over 10 points vertically first. Drag again after a successful drop and cancel an active gesture. The card returns to its last committed position on cancel.

### 击打、长姿势和操作器

简单点击,请使用Pressubable. 长时间内,通过专用动作和对取消的单独回应.

`pressable.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

**检查修改**

制作通常的自带, 持有和拖曳到区域外.

[示例参考](/zh-hans/components/pressable/)

### 竞争和复杂的姿态

制作一个竞争对手、 相位、 指针抓取和取消的表格。 将自己的组合翻译为自动调试。 NAME OF TRANSLATORS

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

按下第二指并关闭窗口取消手势,精确检查一个结果.

[示例参考](/zh-hans/components/gesture-detector/)

## 验证结果

请检查access-date=中的日期值 (帮助) Pan/Tap比赛,Modal Windows取消,指针计数,转换坐标,指针丢失.

## FFCrate 支持的功能

组合的语义和平台事件集在每个主机上检查. 处理器的JS代码被重写.

[FFCrate 文档](/zh-hans/libraries/gestures/) · [主要来源](https://docs.swmansion.com/react-native-gesture-handler/)
