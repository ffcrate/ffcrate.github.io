# Desktop-хост

Открывайте нативные окна, добавляйте свою шапку и размещайте элементы управления в строке меню или области уведомлений.

Платформы — macOS · Windows.

Хосты AppKit и Win32 открывают несколько окон, вызывают системный выбор файлов, работают с буфером обмена и регистрируют шрифты.

`MenuBarExtra` открывает панель FFCrate из строки меню или области уведомлений. `Worker` может продолжать работу при закрытых окнах.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В Desktop откройте второе окно, проверьте контекстное меню и полноэкранный режим.

## JSX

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

## использование

```rust
use ffcrate::{ColorRole, GlobalId, Node, WindowSpec, component, hooks::Scope, view};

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
        <Column background_role={ColorRole::Surface} padding={9.0}>
            <Button key={toggle} action={toggle} label="WindowSpec preview"/>
            {window}
        </Column>
    }
}
```

## Rust API

### Хост и окна

- [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) — Запускает и обслуживает нативные окна и команды.
- [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) — Задаёт маршрут, размеры и оформление окна.
- [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) — Системные команды приложения и окна.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) — Действие кнопки системного оформления.

### Системные службы

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) — Статус-элемент и всплывающая панель.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) — Фоновая периодическая работа.
- [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) — Параметры системного выбора файла.

## Ограничения

- Команды AppKit и Win32 исполняет нативный хост. Геометрию и оформление Scene можно заранее посмотреть в Canvas-превью.
