# תגובות על FFCrate

ארכיון תגיות: Partial Cover

11119 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/software-mansion/react-native-reanimated)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useSharedValue, useDerivedValue` | ערכי use_derived, הודעות עובדים |
| `useSharedValue, withTiming` | `Transition::new, Animate::Width` |
| `runOnUI, runOnJS, useAnimatedReaction` | `Worklet, StoreSignal, ActionKind` |

## הסבת התכונה

תעדו היכן כותבים כל ערך משותף ומי קורא אותו. העבירו תזמונים ופרמטרי קפיץ ל־Motion ושלחו הודעות בבעלות בין תהליכונים.

### ערכים משותפים ותלויים תגובתיים

שמור איזה חוט מחזיק את הערך ומי מפרסם את התמונה.הערך הנגזר ב UI ניתן לחשב מחדש מהתמונה.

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

**בדיקת השינויים**

משנה את המקור במהלך האנימציה ולהשוות את התנוחה הסופית.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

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

**בדיקת השינויים**

Press Grow twice before the first animation completes. The bar should grow from its current displayed width and stop at the newest target.

### עבודה וחזרה של תוצאות

לרשום תוכנית Rust עם המארח.עבור את המטען בבעלות וליישם את התוצאה למדינה על הסצנה.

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

**בדיקת השינויים**

ב- UI, הקש על הכפתור במהלך חישוב ובדוק ביטול.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

קטעו אנימציה שמופעלת בגרירה והתחילו אותה בכיוון ההפוך. השוו את המעבר, את המיקום הסופי ואת ההתנהגות כשהפחתת תנועה פעילה.

## במה FFCrate תומך

הסבו worklets של Reanimated ל־Rust ושחזרו את תלויות הערכים המשותפים שהאנימציה משתמשת בהן. ל־FFCrate יש ממשקי אנימציה ועובדים משלו.

[תיעוד FFCrate](/he/libraries/animation/) · [מקור ראשוני](https://docs.swmansion.com/react-native-reanimated/)
