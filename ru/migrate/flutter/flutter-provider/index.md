# Разработчик: ChangeNotifier FFCrate

Библиотека · Можно перенести

5 248 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/rrousselGit/provider)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Provider, MultiProvider, context.read` | Services и Context |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## Как перенести

Выберите владельца данных и lifetime каждого provider. Передавайте услуги по Services, данные через снимки и use_sync_external_store, вычисляемые значения вынесите в чистые селекторы.

### Зависимости и наследование

Перенесите зависимости и область их жизни. Значения, меняющие дерево, наблюдайте через Context или внешний снимок.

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

Подмените один provider под деревом теста.

[Документация к примеру](/ru/libraries/hooks/#api)

### ChangeNotifier и Consumer

Готовьте неизменяемый снимок перед notify и снимайте подписки с lifecycle. Selector перенесите проекцией нужных полей.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Что проверить**

Обновите значение вне сцены и удалите consumer.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте создание одного экземпляра на нужный scope, две независимые подписки и очистку listener после закрытия.

## Что поддерживается в FFCrate

Семантика inherited rebuild Flutter отличается. Сохраняйте требуемое поведение и измеряйте обновления на месте.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://pub.dev/packages/provider)
