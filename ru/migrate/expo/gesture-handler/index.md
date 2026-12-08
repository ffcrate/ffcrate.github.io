# React Native Gesture Handler - FFCrate

Библиотека · Частичное покрытие

6 810 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/software-mansion/react-native-gesture-handler)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Gesture.Pan, activeOffsetX/Y, failOffsetX/Y` | `GestureDetector, GestureConfig` |
| `Gesture.Tap, LongPress, onFinalize` | Pan/Tap/LongPress и ActionKind |
| `Simultaneous, Race, Exclusive, Manual` | правила GestureConfig и пользовательский автомат |

## Как перенести

Вынесите распознаватели в GestureConfig, явно задайте оси, допустимые границы, мультитач, приоритеты и активные фазы. Для manual gesture соберите автомат над событиями указателя.

### Перетаскивание по одной оси

Перенесите Pan по правилам диапазонов и смещения из официальной документации. Задайте диапазон активации по X, диапазон отказа по Y и один указатель. Прибавляйте суммарное смещение к позиции, сохранённой при последнем успешном отпускании. [Gesture Handler 2.x · Pan gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/2.x/gestures/pan-gesture/)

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

**Что проверить**

Сдвиньте элемент по горизонтали на 8 пунктов, затем за 12. Отдельно начните с вертикального смещения больше 10. Повторите перетаскивание после успешного отпускания и отмените активный жест. При отмене карточка возвращается к последней сохранённой позиции.

### Tap, долгий жест и обработчики

Для простого нажатия используйте Pressable. Для долгого передавайте выделенное действие и отдельную реакцию на отмену.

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

**Что проверить**

Отработайте обычный тап, удержание и перетаскивание за пределы области.

[Документация к примеру](/ru/components/pressable/)

### Конкуренция и сложные жесты

Составьте таблицу конкурентов, фаз, захвата указателя и отмены. Собственные комбинации переводите как автомат над событиями.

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

**Что проверить**

Нажмите вторым пальцем и отмените жест закрытием окна, проверьте ровно один итог.

[Документация к примеру](/ru/components/gesture-detector/)

## Проверка результата

Проверьте конкуренцию Pan/Tap, отмену при модальном окне, pointer count, transform coordinates и потерю указателя.

## Что поддерживается в FFCrate

Семантика комбинаций и набор событий платформы проверяются на каждом хосте. JS-код обработчиков переписывается.

[Документация FFCrate](/ru/libraries/gestures/) · [Первоисточник](https://docs.swmansion.com/react-native-gesture-handler/)
