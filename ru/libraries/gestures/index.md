# Жесты

Распознавайте нажатия, перетаскивание и жесты несколькими пальцами. Объединяйте распознаватели и обрабатывайте нужные фазы жеста.

Платформы — macOS · Windows · Web.

Распознаватели обрабатывают нажатие, удержание, перетаскивание, свайп, масштабирование и поворот. Задайте пороги активации и фазы, которые отправляют действия.

Разрешите распознавателям работать вместе или конкурировать за ввод. Для своего жеста используйте события указателя либо фазы перемещения.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Откройте Gestures. Проверьте жесты на области указателя и ограничения горизонтального перемещения.

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         height={98.0} padding={14.0} radius={10.0}
                         background_role={ColorRole::AccentSoft}>
            <Text wrap={true} text={label}/>
        </GestureDetector>
    }
}
```

## использование

```rust
use ffcrate::{ActionKind, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         class="p-3 bg-accent-soft rounded-lg" height={80.0}>
            <Text text={label}/>
        </GestureDetector>
    }
}
```

## Rust API

### Распознаватели

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) — Нажатия, pan, pinch, поворот, быстрый свайп и наведение.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) — Распознаёт жесты из событий указателя.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) — Ограничения активации, скорости, направления и числа указателей.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) — Одновременное или конкурирующее распознавание.

### Фазы и события

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) — Перемещение, скорость, масштаб, угол и фаза.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) — Отдельное действие для выбранного жеста и фазы.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) — Подписка на сырой поток указателя.

## Ограничения

- Для проверки мультикасания используйте сенсорное устройство. При конфликте pan и прокрутки настройте ограничения осей.
