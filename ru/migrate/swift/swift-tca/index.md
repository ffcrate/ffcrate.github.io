# Композитная архитектура FFCrate

Библиотека · Частичное покрытие

15 047 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/pointfreeco/swift-composable-architecture)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Reducer, StoreOf, Action` | типизированная модель и чистый reduce |
| `@Dependency, TestStore, Effect.cancel` | Services и контролируемые команды |

## Как перенести

Сопоставьте Reducer, Action и State с типизированным update. Для scoped stores определите передачу событий от дочерней сцены, эффекты сделайте явными командами с отменой по ID.

### State, Action и Reducer

Сохраните enum действий и декомпозируйте области состояния. Вывод Effects вынесите в команды приложения.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Что проверить**

Прогоните одну последовательность действий в двух реализациях.

### Dependencies, тестовый store и отмена

Подменяйте внешний источник тестовой реализацией. Для отменяемых эффектов задайте ID и правило при деинициализации дочерней области.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Что проверить**

Проверьте состояние после отмены и повторного старта.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Воспроизведите исходный TestStore trace, отмену по ID и конфликт двух ответов.

## Что поддерживается в FFCrate

TCA dependency overrides и macro observation нужно сопоставить с Services и снимками.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://github.com/pointfreeco/swift-composable-architecture)
