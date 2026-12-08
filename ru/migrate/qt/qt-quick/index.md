# Qt Quick / QML → FFCrate

UI-тулкит · Частичное покрытие

301 звёзд GitHub · Qt Declarative на 2026-12-04. [Источник показателя](https://github.com/qt/qtdeclarative)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Item, Rectangle, anchors, property` | View, параметры и роли |
| `State, Transition, NumberAnimation` | Motion и параметры Pose/Timing |

## Как перенести

Перепишите properties, signals и Timeline в Scene и transition. Для property binding вычисляйте значение на снимке, существующий Qt compositor оставьте для изолированных поверхностей.

### Компоненты, binding и anchors

Перенесите размеры и свойства в явные Rust-входы. Anchor-зависимости заменяйте раскладкой там, где геометрия подтверждена тестом.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Что проверить**

Смените ширину, сравните привязку к правой границе.

[Документация к примеру](/ru/libraries/layout/)

### States, Transitions и Behavior

Запишите входное состояние и позу, а также что происходит при смене цели. Для сложного timeline выделите несколько переходов.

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

В середине анимации смените цель и сравните итог.

[Документация к примеру](/ru/libraries/animation/)

## Проверка результата

Проверьте скорость и реверс перехода, размеры QML layout, мультитач, IME и фокус.

## Что поддерживается в FFCrate

QML интерпретатор и QWidget не являются частями FFCrate.

[Документация FFCrate](/ru/libraries/animation/) · [Первоисточник](https://doc.qt.io/qt-6/qtquick-index.html)
