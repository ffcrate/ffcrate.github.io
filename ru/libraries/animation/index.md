# Анимации

Анимируйте изменение свойств и отклик на нажатие, задавая длительность и кривую перехода.

Платформы — macOS · Windows · Web.

`Transition` задаёт свойство, длительность и кривую перехода. Нативный рендерер вычисляет значения при отрисовке, а DOM использует переходы CSS.

Переходы учитывают настройку уменьшения движения. Для готового анимированного ресурса загрузите Lottie или dotLottie и рисуйте кадры в сцене. [Перенос Lottie](/ru/migrate/react-native/lottie/)

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В Controls нажмите Advance и включите Loading effect. В нативном Storybook также анимируется ширина левой панели.

## JSX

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

## использование

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={8.0}>
            <Spacer key={31} width={width} height={22.0} class="bg-accent rounded-lg"
                    transition={motion}/>
            <Button key={toggle} action={toggle} label="Change width"/>
        </Column>
    }
}
```

## Rust API

### Переходы

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) — Задаёт свойство и длительность в миллисекундах.
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) — Доступные анимируемые свойства.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) — Форма кривой интерполяции.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) — Подключает переход к узлу.

### Интерактивный отклик

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) — Добавляет визуальный отклик на нажатие.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) — Включает эффект ожидания.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) — Сообщает нативному рендереру о предпочтении движения.

## Ограничения

- Интерполяция применяется, когда один и тот же узел получает новое значение свойства. Нативный Canvas и DOM учитывают предпочтение уменьшенного движения.
