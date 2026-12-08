# Декомпозиция FFCrate

Библиотека · Частичное покрытие

2 887 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/arkivanov/Decompose)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ChildStack, ComponentContext` | `NavigationStack + Scope` |
| `StateKeeper, InstanceKeeper, backHandler` | публичное snapshot и модель перехода |

## Как перенести

Сопоставьте child stack, instance keeper и state keeper. Перенесите идентификатор каждого child в NavigationStack и выпишите сериализуемые данные восстановления.

### Destination и дочерние контексты

Конфигурацию дочернего объекта translate в вид и параметры, а идентичность — в ключ экземпляра.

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

Откройте одинаковую цель дважды и сравните состояние.

[Документация к примеру](/ru/libraries/routing/)

### Восстановление и обратный переход

Запишите сериализуемые поля и версию. Восстановление данных и построение runtime handles выполняйте раздельно.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Что проверить**

Сымитируйте смерть процесса и открытие ранее активного child.

## Проверка результата

Проверьте стек при process death, сохранение черновика неактивного child и отмену задач удалённого child.

## Что поддерживается в FFCrate

Нужен собственный persistence model и адаптер lifecycle. Библиотека Decompose не запускается в FFCrate.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://arkivanov.github.io/Decompose/)
