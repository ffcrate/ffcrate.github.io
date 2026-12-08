# ReactiveUI - FFCrate

Библиотека · Нужен адаптер

8 558 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/reactiveui/ReactiveUI)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store и memo |
| `ReactiveCommand, WhenActivated, Dispose` | Scene action, use_effect и cleanup |

## Как перенести

Сопоставьте ReactiveCommand, WhenAnyValue и activation scopes с состоянием и подписками. Отдельно соберите reducers, пользовательские side effects и обработку ошибок.

### Реактивное состояние и селекторы

Обновляйте неизменяемый снимок модели по нужным изменениям, ограничьте сравнение проекцией нужных полей.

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

Два изменения подряд должны дать последний снимок.

[Документация к примеру](/ru/libraries/hooks/#api)

### ReactiveCommand и activation

Доступность команды перенесите в вычисляемый enabled. Подписки зоны активации закрывайте в cleanup.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Что проверить**

Повторно активируйте экран и проверьте одну подписку.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сверьте отмену команды при уходе, replay свойств, фокус и error после delayed emission.

## Что поддерживается в FFCrate

Rx-планировщики и цепочки вычислений ReactiveUI воспроизводятся на границе конкретного сценария.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://www.reactiveui.net/docs/)
