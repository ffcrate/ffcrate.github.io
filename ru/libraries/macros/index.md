# Макросы разметки

Опишите дерево на JSX внутри Rust. Имена классов и объявления маршрутов проверяются при сборке.

Платформы — macOS · Windows · Web.

`view!` разворачивает теги и свойства JSX в вызовы Rust. Внутри фигурных скобок пишется обычный Rust.

`classes!` проверяет имена классов при компиляции. `#[component]` использует имена переменных как ключи слотов хуков. `file_routes!` строит таблицу маршрутов по файлам.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate --example counter
```

Готовый пример из examples/counter.rs собирает JSX-подобную разметку и показывает живое состояние.

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## использование

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### Разметка и стиль

- [`view!`](/api/rust/ffcrate/macro.view.html) — Собирает контейнеры, встроенные контролы и слои из типизированных JSX-тегов.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) — Проверяет утилиты и возвращает набор правил.

### Компоненты и маршруты

- [`component`](/api/rust/ffcrate_macros/attr.component.html) — Привязывает хуки к именам слотов и регистрирует имя для DevTools.
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) — Создаёт таблицу маршрутов из файлов на этапе сборки.

## Ограничения

- Зависимость на макросы приходит через ffcrate. Свойства и классы проверяются при компиляции исходника.
