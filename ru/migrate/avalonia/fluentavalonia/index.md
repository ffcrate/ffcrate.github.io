# FluentAvalonia - FFCrate

Библиотека · Частичное покрытие

1 630 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/amwx/FluentAvalonia)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | ColorRole и типизированные Icon |

## Как перенести

Сопоставьте NavigationView, заголовок, InfoBar и темы Fluent с View, NavigationStack, Toast и кастомной шапкой. Сохраните роли состояния и команды.

### NavigationView, ContentDialog и Settings

Перенесите header, раскрываемое содержимое и его состояние. Навигацию и модальный слой храните независимо.

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**Что проверить**

Раскройте настройки, смените вкладку и вернитесь.

[Документация к примеру](/ru/components/disclosure/)

### Theme и иконки

Сопоставьте режимы темы и варианты иконок. Проверяйте общий контраст и семантические имена операций.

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

Проверьте тему при активном контекстном меню.

[Документация к примеру](/ru/libraries/theme/)

## Проверка результата

Проверьте раскрытие навигации и системное масштабирование, возврат фокуса и темы на двух хостах.

## Что поддерживается в FFCrate

Используйте тему FFCrate для общего интерфейса и подберите собственные визуальные параметры для нужной платформы.

[Документация FFCrate](/ru/libraries/controls/) · [Первоисточник](https://github.com/amwx/FluentAvalonia)
