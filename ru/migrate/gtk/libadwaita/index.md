# Либадвайта - FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | ColorRole, Theme и режим хоста |

## Как перенести

Перенесите preferences rows, navigation split и offline state в типизированные контролы и adaptive View. Сохраните обычную смену темы и keyboard shortcuts.

### Панели и диалоги

Сведите настройки к секциям и сохраните порядок клавиатуры. Для adaptive stack измерьте размер рабочего окна.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Что проверить**

Проверьте Back из настроек и Escape в подтверждении.

[Документация к примеру](/ru/components/dialog/)

### Темы и системные предпочтения

Перенесите токены и семантику состояний. Системное предпочтение применяется на уровне хоста, а локальные варианты — в дереве.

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

Смените тему во время открытого диалога.

[Документация к примеру](/ru/libraries/theme/)

## Проверка результата

Проверьте узкое и широкое окно, возврат из details и фокус ассистивных технологий.

## Что поддерживается в FFCrate

GNOME appearance и специфические виджеты libadwaita требуют собственного дизайна или сохранения GTK.

[Документация FFCrate](/ru/libraries/controls/) · [Первоисточник](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
