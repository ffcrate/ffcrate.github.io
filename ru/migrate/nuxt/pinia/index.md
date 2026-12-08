# Пиния - FFCrate

Библиотека · Можно перенести

14 776 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vuejs/pinia)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `defineStore, state, actions` | тип состояния и действия Scene |
| `getters, storeToRefs, $subscribe` | use_memo и use_sync_external_store |

## Как перенести

Перенесите state/actions в Rust, getters оставьте чистыми функциями, а снимки выдавайте через подписки. Для useStore за пределами компонента передавайте ссылку на store явно или через Services.

### Состояние и actions

Сохраните отдельный экземпляр каждого store и явные переходы. Patch применяйте через enum сообщения или запись Rust-полей.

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

Воспроизведите изменение и сброс выбранного заказа.

### Getters, подписки и SSR

Подключите снимок состояния источника. На SSR создавайте его на запрос, чтобы пользовательские значения не разделялись.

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

Откройте две независимые SSR-сессии и обновите один store.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте неявные мутации, подписку на одно поле, смену scope и взаимодействие с HMR.

## Что поддерживается в FFCrate

Плагины Pinia и Vue devtools не исполняются.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://pinia.vuejs.org/introduction.html)
