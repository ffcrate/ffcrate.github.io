# Библиотека тестирования FFCrate

Библиотека · Частичное покрытие

19 706 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/testing-library/react-testing-library)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate Harness, AccessibleRole, действия |
| `waitFor, findBy*, act` | Harness::tick, явные состояния Resource |

## Как перенести

Перепишите тесты вокруг доступных имён, ролей и пользовательских действий. Проверки сцены выполняйте в Testkit, браузерные сценарии оставьте в E2E.

### Поиск роли и пользовательские события

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[Документация к примеру](/ru/components/button/)

### Ожидание, cleanup и асинхронность

Сделайте ожидание воспроизводимым с test producer. Проверьте ожидание, результат и очистку, не привязываясь к деталям внутреннего дерева.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Что проверить**

После ухода не надо получать новый текст от завершившегося запроса.

## Проверка результата

Сравните начальный фокус, отправку формы и объявление ошибки на тех же входных данных.

## Что поддерживается в FFCrate

DOM-запросы Testing Library остаются применимы к веб-странице. Для нативного хоста используйте его семантическое дерево.

[Документация FFCrate](/ru/api/#ffcrate-testkit) · [Первоисточник](https://testing-library.com/docs/react-testing-library/intro/)
