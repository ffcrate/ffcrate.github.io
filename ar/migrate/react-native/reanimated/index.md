# React Native Reanimated ⁇ FFCrate

المكتبة؛ التغطية الجزئية

11,119 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/software-mansion/react-native-reanimated)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useSharedValue, useDerivedValue` | قيم النطاق، use_derived، رسائل الموظفين |
| `useSharedValue, withTiming` | `Transition::new, Animate::Width` |
| `runOnUI, runOnJS, useAnimatedReaction` | `Worklet, StoreSignal, ActionKind` |

## انقل الوظيفة

سجّل موضع كتابة كل قيمة مشتركة والجهات التي تقرؤها. انقل التوقيت ومعاملات النابض إلى Motion، ومرّر رسائل مملوكة بين الخيوط.

### القيم المشتركة والعاليات التفاعلية

إنقاذ أي خيط يحمل القيمة ومن ينشر الصورة يمكن إعادة حساب القيمة المشتقة في وحدة التفتيش المشتركة من الصورة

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

**التحقّق من التغييرات**

غيّر المصدر أثناء التصويب ومقارنة الوضع النهائي.

[مرجع المثال](/ar/libraries/hooks/#api)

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

**التحقّق من التغييرات**

Press Grow twice before the first animation completes. The bar should grow from its current displayed width and stop at the newest target.

### العمل وعودة النتائج

السجل(أ) Rust برنامج مع المضيف، مرر الحمولة الملكية وطبق النتيجة على الولاية في مسرح الجريمة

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

**التحقّق من التغييرات**

On the UI, press the blue during the calculation and check for cancellation.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

اقطع حركة بدأت بالسحب وشغّلها في الاتجاه المعاكس. قارن لحظة الانتقال والموضع النهائي والسلوك مع تقليل الحركة.

## ما يدعمه FFCrate

انقل worklets الخاصة بـ Reanimated إلى Rust وأعد بناء اعتماديات القيم المشتركة التي تستخدمها الحركة. لدى FFCrate واجهات مستقلّة للحركة والعمّال.

[توثيق FFCrate](/ar/libraries/animation/) · [المصدر الرئيسي](https://docs.swmansion.com/react-native-reanimated/)
