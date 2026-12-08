# GestureDetector

Передавайте сцене фазы нажатия, перемещения, масштабирования и других настроенных жестов.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/gesture-detector/) · [Встроенный пример](/playground/embed/components/gesture-detector/)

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

## Пример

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

## Методы

- `Node::gestures` (`Gesture`) — Маска распознаваемых жестов для Node::detector.
- `gesture_config` (`GestureConfig`) — Условия активации и композиция.
- `on_gesture` (`(Gesture, GesturePhase, u64)`) — Действие конкретного жеста и фазы.
- `on_pointer` (`u64`) — Действие для необработанных событий указателя.

### Распознавание

Подберите набор жестов для поверхности. В примере доступны нажатие, перетаскивание, масштабирование двумя указателями и долгое нажатие. Сцена получает событие с координатами и, для подходящих жестов, скоростью или масштабом.

### Пороги и составные жесты

`GestureConfig` задаёт дистанцию, задержку, допустимые диапазоны осей и порядок конкурирующих распознавателей. Регистрируйте нужные фазы через `on_gesture`. Передайте `on_pointer`, когда нужен распознаватель поверх сырых фаз указателя.

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
