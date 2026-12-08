# React Native Reanimated — FFCrate

Библиотека · Частичное покрытие

11 119 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/software-mansion/react-native-reanimated)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useSharedValue, useDerivedValue` | Scope values, use_derived, сообщения worker |
| `useSharedValue, withTiming` | `Transition::new, Animate::Width` |
| `runOnUI, runOnJS, useAnimatedReaction` | `Worklet, StoreSignal, ActionKind` |

## Как перенести

Для каждого shared value запишите, где его меняют и кто его читает. Перенесите длительности и параметры пружин в Motion. Между потоками передавайте сообщения с владением.

### Shared values и реактивные зависимости

Сохраните, какой поток владеет значением и кто публикует снимок. Производное значение в UI можно пересчитывать по снимку.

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

**Что проверить**

Измените источник во время анимации и сравните итоговую позу.

[Документация к примеру](/ru/libraries/hooks/#api)

### Анимация ширины полосы

В первом уроке ширина меняется через shared value. Здесь нажатие обновляет целевую ширину, а переход анимирует один и тот же узел. Сохраняйте его ключ при каждом обновлении цели. [Reanimated · Your First Animation](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/your-first-animation/)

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

**Что проверить**

Дважды нажмите Grow до завершения первой анимации. Полоса должна продолжить расти от текущей отображаемой ширины и остановиться на последнем заданном значении.

### Worklet и возврат результата

Зарегистрируйте Rust-программу у хоста. Передавайте owned payload и применяйте результат к состоянию на стороне сцены.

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

**Что проверить**

На UI нажимайте кнопку во время вычисления и проверьте отмену.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Прервите анимацию, запущенную перетаскиванием, и начните её в обратную сторону. Сравните момент перехвата, конечную позицию и поведение с уменьшением движения.

## Что поддерживается в FFCrate

Перепишите worklets Reanimated на Rust и перенесите зависимости общих значений, от которых зависит анимация. У FFCrate свои API анимаций и воркеров.

[Документация FFCrate](/ru/libraries/animation/) · [Первоисточник](https://docs.swmansion.com/react-native-reanimated/)
