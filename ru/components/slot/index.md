# Slot

Заменяйте дочерний экран, сохраняя общую раскладку и её хуки.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/slot/) · [Встроенный пример](/playground/embed/components/slot/)

## JSX

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn example(cx: &mut Scope<'_>, route: &View, page: Node) -> Node {
    let id = GlobalId::new(cx.action("outlet"));
    Slot::new(id).render(cx.model(), route, (), page, |_, outlet| {
        view! { <Column gap={12.0}>
            <Text text="Accountability" bold={true}/>
            {outlet}
        </Column> }
    })
}
```

## Пример

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn route_slot(cx: &mut Scope<'_>) -> Node {
    let details = use_state(|| false);
    let switch = on_press(|e| details.update(e, |value| !value));
    let route = if *details.get() {
        "/details/"
    } else {
        "/overview/"
    };
    let view = View {
        window: cx.window(),
        route: route.into(),
    };
    let title = if *details.get() {
        "Project Atlas details"
    } else {
        "Project overview"
    };
    let page = view! { <Text text={title} bold/> };
    let shell_title = knob(cx, "slot", "label");
    let shell = Slot::new(GlobalId::new(45)).render(cx.model(), &view, (), page, |_, outlet| {
        view! {
            <Column gap={10.0}>
                <Text text={shell_title} bold/>
                <Input key={46} placeholder="Enter the note in the common panel."/>
                {outlet}
            </Column>
        }
    });
    view! {
        <Column gap={10.0}>
            {shell}
            <Button key={switch} action={switch} label="Change the screen"/>
        </Column>
    }
}
```

## Методы

- `Slot::new` (`GlobalId`) — Стабильный ID общей оболочки в окне.
- `render` (`model, view, inputs, page, layout`) — Устанавливает страницу в контейнер общей раскладки.
- `dispatch` (`model, action, commands, layout`) — Передаёт действия в область хуков оболочки.

### Общая оболочка

Расположите заголовок, меню или редактор рядом с `outlet`. При смене маршрута передайте новую страницу. Для одной раскладки сохраняйте тот же `GlobalId`.

### Граница обновления

FFCrate переиспользует построенную оболочку, пока совпадают её входы и значения прочитанной модели. Если активный пункт меню влияет на вид оболочки, передайте его в `inputs`. В примере введите заметку и смените экран.

### Файловая навигация

Экспортируйте функцию `layout` из `_layout.rs` и вставьте переданный Slot в дерево. `Match::render_layouts` вкладывает оболочки по каталогам. В истории File layouts переключение Summary и Details сохраняет черновик, счётчик и прокрутку обоих журналов.

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
