# Shadcn/ui - FFCrate

Библиотека · Частичное покрытие

129 902 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/shadcn-ui/ui)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `components.json, CSS variables, cva` | Theme, ColorRole, параметры компонента |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## Как перенести

Пройдите по сгенерированным исходникам в своём проекте. Сведите дизайн-токены к ролям, variants — к параметрам Button/View. Dialog и Dropdown соберите из своих компонентов.

### Сгенерированные исходники и токены

Читайте исходные компоненты внутри приложения. Варианты, вычислявшиеся через cva, передайте атрибутами и собственными Rust-функциями.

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

Сверьте visual variants и состояния отключения в обеих темах.

[Документация к примеру](/ru/libraries/theme/)

### Замена компонентов вручную

Соберите тот же комплект из узлов FFCrate и проверьте обработчики. Сторонний registry при этом больше не читает новый код.

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**Что проверить**

Проверьте открытие, взаимодействие с клавиатурой и закрытие слоя.

[Документация к примеру](/ru/components/bottom-sheet/)

## Проверка результата

Сверьте состояние клавиатуры, контраст обеих тем и таблицу на небольшом мобильном экране.

## Что поддерживается в FFCrate

Пакетный реестр и автоматический импорт UI-компонентов не переносятся.

[Документация FFCrate](/ru/libraries/theme/) · [Первоисточник](https://ui.shadcn.com/docs)
