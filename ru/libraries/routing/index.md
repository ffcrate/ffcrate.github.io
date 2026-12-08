# Навигация и deep links

Определяйте маршруты по файлам, сохраняйте состояние при возврате назад и открывайте приложение по глубокой ссылке.

Платформы — macOS · Windows · Web.

`NavigationStack` хранит черновик, фокус и прокрутку отдельно для каждой записи. При возврате открывается предыдущая запись со своим состоянием.

На компьютере зарегистрируйте URL-схему, чтобы ОС передавала глубокие ссылки приложению. В браузере роутер сопоставляет путь и параметры и обрабатывает историю.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В File layouts введите черновик, прокрутите журналы и переключитесь между Summary и Details.

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## использование

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### Файловые маршруты

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) — Формирует маршруты на этапе сборки.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) — Находит маршрут и его динамические параметры.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) — Вставляет страницу во вложенные Slot.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) — Передаёт действие обработчикам активной оболочки.

### Стек и переходы

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html) — Хранит последовательность экземпляров экранов в модели.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) — Связывает представление с текущей записью стека.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) — Выводит ключ узла из идентичности конкретного экрана.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) — Разбор ссылки и проверка регистрации приложения.

## Ограничения

- В браузере переходы работают в истории страницы. Для возврата из браузера в нативное приложение зарегистрируйте свою URL-схему в пакете ОС.
