# Оригинальное название: FFCrate

Библиотека · Частичное покрытие

36 057 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/motiondivision/motion)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | Presence, Hero, стабильные ключи |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## Как перенести

Отделите жесты, transitions, layout и presence. Перенесите свойства в Motion/Pose/Timing, shared layout — в Hero, mount/unmount — в lifecycle-анимации.

### Animate, variants и transitions

Запишите исходную и конечную позы, длительность и easing. При смене цели измеряйте движение от текущего положения.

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

**Что проверить**

Прервите переход в середине и смените цель.

[Документация к примеру](/ru/libraries/animation/)

### AnimatePresence и shared layout

Привяжите уход к жизненному циклу слоя, а общий объект — к стабильной идентичности. Анимация исчезновения требует сохранить узел на время перехода.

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

**Что проверить**

Закройте и сразу откройте слой, проверьте отсутствие лишнего монтажа.

[Документация к примеру](/ru/libraries/layers/)

### Drag, motion values и reduced motion

У жеста опишите пределы и владельца прокрутки, у анимации — интерполяцию и прекращение. Учитывайте системное предпочтение движения.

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

Медленно потяните диагонально, отмените и повторите с reduced motion.

[Документация к примеру](/ru/components/gesture-detector/)

## Проверка результата

Проверьте реверс в середине перехода, завершение при смене маршрута и reduced motion.

## Что поддерживается в FFCrate

Движку нужен ручной перенос таймингов, измерений и MotionValue.

[Документация FFCrate](/ru/libraries/animation/) · [Первоисточник](https://motion.dev/docs/react-layout-animations)
