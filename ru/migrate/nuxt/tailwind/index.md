# Tailwind CSS - FFCrate

Инструмент · Частичное покрытие

99 118 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/tailwindlabs/tailwindcss)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `flex, grid, gap, p-*` | View и classes! |
| `dark:, hover:, sm:, arbitrary values` | роли цветов, состояние UI, метрики окна |

## Как перенести

Перенесите палитру и интервалы на семантические классы. Замените flex/grid и состояния hover/focus на поддерживаемые утилиты FFCrate. Варианты, зависящие от размера экрана, выразите раскладкой.

### Утилиты и раскладка

Перепишите поддерживаемые утилиты на совместимые классы FFCrate. CSS-specific значения представьте полями View.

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

Проверьте direction, gap, wrap и min-size в узком контейнере.

[Документация к примеру](/ru/libraries/layout/)

### Темы и условия

Перенесите значение темы как роль. Breakpoint вычисляйте по измерению, а выпадающие селекторы — по состоянию конкретного компонента.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Что проверить**

Смените тему и повторите тест на узком и широком экране.

[Документация к примеру](/ru/libraries/theme/)

## Проверка результата

Сравните порядок переопределений, перенос строк, размеры на 320 и 1440 px, RTL и высокую контрастность.

## Что поддерживается в FFCrate

Фреймворк не разбирает конфиг Tailwind и произвольный CSS на нативном холсте.

[Документация FFCrate](/ru/guides/styling/) · [Первоисточник](https://tailwindcss.com/docs/styling-with-utility-classes)
