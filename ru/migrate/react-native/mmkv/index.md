# React Native MMKV → FFCrate

Библиотека · Частичное покрытие

8 534 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/margelo/react-native-mmkv)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | версионированный экспорт и Store |
| `useMMKVString, addOnValueChangedListener` | Store и use_sync_external_store |

## Как перенести

В действующей версии выгрузите нейтральный версионированный набор ключей и значений. Откройте его во временном Store и атомарно опубликуйте после проверки, а секреты перенесите в ffcrate-secrets.

### Форматы и миграция ключей

Экспортируйте ключи через работающий MMKV. Сохраните типы, значения Unicode и версию и повторно прочитайте перед публикацией.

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

Испытайте повтор после прерывания и проверьте, что старые данные остаются читаемыми.

### Синхронное чтение и listeners

Прочитайте начальный снимок, а уведомления направьте после успешной записи. Секреты выгружайте отдельно через защищённый адаптер.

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

Поменяйте значение из другого экрана и убедитесь, что снимок обновился.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте повторный импорт после прерывания, типы, значения Unicode и отсутствие секретов в диагностике.

## Что поддерживается в FFCrate

Хранилище FFCrate поддерживает mmap на нативных хостах. Двоичный формат MMKV несовместим.

[Документация FFCrate](/ru/libraries/storage-options/) · [Первоисточник](https://github.com/margelo/react-native-mmkv)
