# Свифт-наблюдение FFCrate

API и стандарты · Можно перенести

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Observable, @State, withObservationTracking` | State и Scope, вычисление по снимку |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## Как перенести

Соберите immutable snapshot состояния. Для Binding пишите Action вместо шаринга изменяемой ссылки. Для наблюдений вне дерева используйте use_sync_external_store.

### Модель, state и считывание

Вынесите изменяемые входы из наблюдаемого объекта. Выбор, принадлежащий одному экземпляру, достаточен как собственный state.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Что проверить**

Проверьте изменение двух независимых объектов.

[Документация к примеру](/ru/libraries/hooks/#api)

### Связь с существующей моделью

Пока Swift-источник сохранён, публикуйте типизированный снимок после изменения. Подписку поддерживайте и очищайте на границе.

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

Измените модель вне экрана и убедитесь в обновлении.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Перезапустите экран после замены объекта, сравните обновление отдельных подписчиков и свежесть значения.

## Что поддерживается в FFCrate

Автоматического трекинга чтения из @Observable в Rust нет.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://developer.apple.com/documentation/observation)
