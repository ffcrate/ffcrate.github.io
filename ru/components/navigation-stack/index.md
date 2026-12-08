# NavigationStack

Откройте новый экран и восстановите состояние предыдущего при возврате.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/navigation-stack/) · [Встроенный пример](/playground/embed/components/navigation-stack/)

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let back = on_press(|e| { NavigationStack::load(e.model, window, "report", "list").pop(e.model); });
    let pages = NavigationStack::load(cx.model(), window, "report", "list");
    pages.render(|screen| view! { <Column gap={10.0}>
        <Text text={screen.route()}/>
        <Button key={back} action={back} label="Back to" enabled={pages.can_pop()}/>
    </Column> })
}
```

## Пример

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

## Методы

- `load` (`(&Model, window, name, root route)`) — Загружает отдельный стек для окна.
- `push / replace` (`(&mut Model and the route`) — Создаёт новый экземпляр экрана.
- `pop / pop_to_root` (`&mut Model`) — Возвращает сохранённые экраны и удаляет снятые записи.
- `render` (`fn(&Screen) → Node`) — Создаёт дерево активного экрана через переданное замыкание.

### Состояние посещения

Откройте детали, создайте второй экземпляр деталей и вернитесь назад. `Screen::key` выделяет редакторам и скроллу отдельные ключи на каждое посещение, даже если маршрут совпадает.

### Операции со стеком

`push` добавляет экземпляр, `pop` возвращает предыдущий с его состоянием, `replace` создаёт новый экземпляр на той же глубине. `pop_to_root` удаляет верхние записи и их значения. Для URL используйте Link и файловые маршруты.

[Rust API](/api/rust/ffcrate/struct.NavigationStack.html)
