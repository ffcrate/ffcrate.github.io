# Wayland / Linux десктоп FFCrate

API и стандарты · Нужно добавить

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | собственный host adapter, Windows/macOS хосты |
| `wl_seat, text-input, pointer` | граница Events и WindowCommand |

## Как перенести

Определите, нужен ли нативный Linux. Пока сохраняйте прежний GTK/Qt/winit хост или используйте FFCrate Web. Для нового хоста заложите compositor API, clipboard, IME и desktop portals.

### Поверхность и configure

Для Wayland оставьте платформенный слой до появления и проверки нужного хоста. Согласуйте масштаб, resize и жизненный цикл поверхности.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Что проверить**

Испытайте смешанный DPI и смену fullscreen.

[Документация к примеру](/ru/libraries/desktop/)

### Ввод, seat и композиция

Преобразуйте события ввода и запросы IME в протокол сцены. Хост отвечает за drag, focus, ввод и освобождение поверхности.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Проверьте переключение layout клавиатуры и фокус при втором окне.

## Проверка результата

Проверьте fractional scaling, копирование, системный диалог, Wayland focus, screen reader и множественные окна.

## Что поддерживается в FFCrate

У FFCrate готовые нативные хосты macOS/Windows/iOS/Android. Linux требует отдельного бэкенда.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://wayland.freedesktop.org/docs/html/)
