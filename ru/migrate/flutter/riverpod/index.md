# Риверпод - FFCrate

Библиотека · Частичное покрытие

7 437 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/rrousselGit/riverpod)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | Services, use_service, подписка |
| `FutureProvider.family, AsyncValue, autoDispose` | Resource<Result>, ID ключа и отмена |

## Как перенести

Перенесите providers в типизированные Services и хранилища. AsyncValue сохраните как enum состояния, family — как map по параметрам, autoDispose — как владелец, закрывающий задачу в cleanup.

### Provider, Scope и override

Фабрики сервисов перенесите в корневые и вложенные области. read/watch различайте по необходимости обновления вида.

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

Подмените API в одной области и посмотрите состояние соседней.

[Документация к примеру](/ru/libraries/hooks/#api)

### AsyncValue, families и autoDispose

Перенесите loading/data/error как отдельные состояния. Меняющийся параметр создаёт новый ключ запроса; настройте cleanup при размонтировании.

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

Уйдите во время Future и войдите в другой экземпляр с новым параметром.

## Проверка результата

Проверьте override в тесте, отмену при уходе, snapshots двух параметров и обновление provider при возвращении.

## Что поддерживается в FFCrate

Provider graph и кодогенерация Riverpod автоматически не строятся.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://riverpod.dev/docs/introduction/getting_started)
