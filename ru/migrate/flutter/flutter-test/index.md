# Flutter_test / Integration_test → FFCrate

Инструмент · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate Harness, tick, tap и семантика |
| `integration_test, golden, Semantics` | Storybook, Testkit и реальные хосты |

## Как перенести

Соберите сцену и семантику в Testkit, определите явное время Tick и тесты state/route. Системные поверхности, клавиатуру и уведомления проверяйте на симуляторах или устройствах.

### Накачка кадра и касания

Создайте сцену с fixture и фиксированным временем. Ищите элемент по роли/имени и передайте действие обычному хосту теста.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Что проверить**

После нажатия должен измениться доступный текст кнопки.

[Документация к примеру](/ru/components/button/)

### Навигация, снимки и семантика

Один сценарий исполните на headless, затем подтвердите нативный фокус и Back на устройстве. Для золотых кадров фиксируйте размеры и тему.

`routing.rs`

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

**Что проверить**

Проверьте возврат к черновику и чтение скринридером.

[Документация к примеру](/ru/libraries/routing/)

## Проверка результата

Воспроизведите тест через tap/input/scroll и сравните снимки с одинаковыми размерами, фонтами и платформой.

## Что поддерживается в FFCrate

Golden Flutter не сопоставляется побайтно с иным рендерером. Нужен эталон FFCrate.

[Документация FFCrate](/ru/api/#ffcrate-testkit) · [Первоисточник](https://docs.flutter.dev/testing)
