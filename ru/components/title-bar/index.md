# TitleBar

Добавьте область, за которую можно перетаскивать окно с собственной шапкой.

Платформы — macOS и Windows.

[Storybook Контроль](/playground/components/title-bar/) · [Встроенный пример](/playground/embed/components/title-bar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, title: &str) -> Node {
    view! { <TitleBar><Text text={title}/></TitleBar> }
}
```

## Пример

```rust
use ffcrate::{ActionKind, Align, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn title_bar(cx: &mut Scope<'_>) -> Node {
    let x = use_state(|| 0_f32);
    let y = use_state(|| 0_f32);
    let pan = on(ActionKind::PanMove, |event| {
        if let Some(gesture) = event.action.gesture {
            x.update(event, |offset| {
                (offset + gesture.delta.x).clamp(-20.0, 20.0)
            });
            y.update(event, |offset| {
                (offset + gesture.delta.y).clamp(-32.0, 32.0)
            });
        }
    });
    let restore = on_press(|e| restore_window(e, "title-bar"));
    let bar = view! {
        <TitleBar key={pan} action={pan} gestures={Gesture::PAN} background_role={ColorRole::Control}>
            <Text text="Project summary"/>
        </TitleBar>
    };
    preview_window(
        bar,
        knob(cx, "title-bar", "window-mode"),
        restore,
        *x.get(),
        *y.get(),
    )
}

fn preview_window(bar: Node, mode: &str, restore: u64, x: f32, y: f32) -> Node {
    if mode == "minimized" || mode == "closed" {
        let status = if mode == "closed" {
            "The window closed"
        } else {
            "The window turned"
        };
        return view! {
            <Column align={Align::Center} gap={9.0}>
                <Text text={status}/>
                <Button key={restore} action={restore} label="Open the window"/>
            </Column>
        };
    }
    if mode == "maximized" {
        view! {
            <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                    background_role={ColorRole::Surface} height={142.0}>
                {bar}
                <Text text="The window opened" padding={13.0}/>
            </Column>
        }
    } else {
        view! {
            <Column align={Align::Center}>
                <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                        background_role={ColorRole::Surface} translate={(x, y)}>
                    {bar}
                    <Text text="Working area" padding={13.0}/>
                </Column>
            </Column>
        }
    }
}
```

## Методы

- `WindowSpec::custom_chrome` (`bool`) — Включает пользовательское оформление окна.
- `Node::title_bar` (`() → Node`) — Строит шапку с областью перетаскивания.
- `window_drag_region` (`bool`) — Отмечает дополнительную область системного перетаскивания.

### Пользовательский заголовок окна

Создайте окно с `WindowSpec::custom_chrome(true)`. Поместите в шапку название приложения, команды навигации и системные кнопки. Оставьте свободный участок для перетаскивания окна.

### Проверка в системе

Откройте Desktop в нативном Storybook и проверьте перетаскивание, сворачивание и полноэкранный режим. Цвет шапки можно выбрать из той же роли, что и фон панели.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.title_bar)
