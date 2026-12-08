# GLib / GObject → FFCrate

Библиотека · Нужен адаптер

1 778 звёзд GitHub · GLib mirror на 2026-12-04. [Источник показателя](https://github.com/GNOME/glib)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `GObject properties, signal, notify` | типизированный снимок и StoreSignal |
| `MainContext, idle_add, GTask` | команды и Worklet |

## Как перенести

Перенесите подписки signal, MainContext и GSource таймеры в lifecycle владельца. Состояние отдавайте через snapshot. При FFI опишите потоки владения и отключение сигналов.

### Properties, notify и модель

Отделите данные GObject от владения GLib. Нативный адаптер передаёт снимок при нужном notify, cleanup разрывает соединение.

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

Проверьте начальное чтение и удаление listener.

[Документация к примеру](/ru/libraries/hooks/#api)

### Основной цикл и фоновые задачи

Сохраните GLib цикл у старого хоста, если он ещё обслуживает поверхность. Масштабные задачи передавайте с отменяемым ID.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Что проверить**

Завершите окно во время задания и проверьте cleanup.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте отмену GTask, удаление таймера и отсутствие вызова после shutdown.

## Что поддерживается в FFCrate

Главный цикл GLib остаётся в GTK-хосте. FFCrate опирается на собственные циклы ОС.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://docs.gtk.org/glib/)
