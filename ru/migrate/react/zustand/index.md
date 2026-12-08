# Zustand → FFCrate

Библиотека · Можно перенести

59 165 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/pmndrs/zustand)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `create, vanilla store, subscribe` | `use_sync_external_store, StoreSignal` |
| `useStore(selector), shallow, persist` | use_memo и версионированное состояние |

## Как перенести

Поднимите Rust-store с типизированным состоянием. Возвращайте подписчикам выбранный неизменяемый снимок через use_sync_external_store, а persist выделите в версионированный формат.

### Создание store, set и подписка

Передавайте подписку и чистое чтение снимка. Модель store может оставаться самостоятельным Rust-типом.

**Исходная интеграция**

```tsx
import { create } from "zustand";

const useRevision = create<{ value: number; refresh: () => void }>(
  set => ({ value: 0, refresh: () => set(state => ({ value: state.value + 1 })) }),
);
export function Revision() {
  const { value, refresh } = useRevision();
  return <button onClick={refresh}>Revision {value}</button>;
}
```

**API FFCrate для переноса**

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

Обновление вне компонента должно дойти до подписчика без пересоздания экрана.

[Документация к примеру](/ru/libraries/hooks/#api)

### Селекторы и persist

Сохраните производные значения по входам. Для persist перенесите ключ, версию и выбор полей перед открытием нового приложения.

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

Проверьте частичный снимок и несовместимую версию хранилища.

## Проверка результата

Поменяйте два независимых поля и проверьте, что потребитель второго не обновляется при первом. Затем восстановите состояние после запуска.

## Что поддерживается в FFCrate

Схему сериализации, middleware и источник времени определяет приложение.

[Документация FFCrate](/ru/libraries/hooks/#api) · [Первоисточник](https://zustand.docs.pmnd.rs/)
