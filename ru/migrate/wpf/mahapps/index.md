# MahApps.Metro - FFCrate

Библиотека · Частичное покрытие

9 841 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/MahApps/MahApps.Metro)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | Theme, ColorRole, классы |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## Как перенести

Перенесите resource dictionary в палитру и роли. Выпишите параметры MetroWindow, Flyouts и пользовательских диалогов, затем перенесите их в WindowSpec и слои.

### Темы, акценты и ресурсы

Перенесите акценты и роли, проверьте яркость и контраст независимо от системной темы.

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

Откройте одну и ту же панель в светлой и тёмной темах.

[Документация к примеру](/ru/libraries/theme/)

### MetroWindow, Flyouts и dialogs

Сопоставьте chrome окна и порядок слоёв, включая клавиатуру и закрытие.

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

Проверьте move, maximize и возврат фокуса из Dialog.

[Документация к примеру](/ru/components/dialog/)

## Проверка результата

Проверьте контраст активной темы, окно при другом DPI и переход фокуса в Flyout.

## Что поддерживается в FFCrate

Платформенные визуальные эффекты и точная форма контролов потребуют собственной настройки.

[Документация FFCrate](/ru/libraries/theme/) · [Первоисточник](https://github.com/MahApps/MahApps.Metro)
