# gtk-rs → FFCrate

Библиотека · Нужен адаптер

2 360 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/gtk-rs/gtk4-rs)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | Node, View и сцена |
| `glib::clone!, connect_*, MainContext` | use_effect, StoreSignal и хост |

## Как перенести

Сохраните Rust-модель данных и выделите GTK-обвязку. Перенесите один экран с layout, гестурами и подписками в Scene, а системные действия GTK передавайте через интерфейс.

### Объекты GTK и Rust-виды

Ядро домена можно переиспользовать на Rust. Отделите gtk4 объекты от Rust-структур и постройте новый UI из данных.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Что проверить**

Одна fixture даёт одинаковые ключи и текст строки.

### Rc, glib::clone и подписки

Не переносите указатели GTK в дерево. Используйте snapshot и сигнал на границе Rust-хоста, снимите connect при закрытии.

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

Меняйте исходную модель после закрытия и проверяйте отсутствие вызова.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте порядок фокуса, Drag and Drop, закрытие диалога и обновление данных после возврата.

## Что поддерживается в FFCrate

Для нативного Linux используйте существующий хост при пилоте. Браузер и поддерживаемые нативные хосты можно собирать из общей сцены.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
