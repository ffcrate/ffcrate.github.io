# @ionic/storage → FFCrate

Библиотека · Частичное покрытие

456 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/ionic-team/ionic-storage)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Ionic Storage create, drivers, keys` | версионированный экспорт и Store |
| `get, set, remove, ready` | готовность snapshot и StoreSignal |

## Как перенести

Сохраните пространство имён, схему ключей и явный экспорт данных действующего приложения. Разнесите нативную базу, preferences и секреты, а браузерное хранилище привяжите к origin.

### Драйвер, тип значения и миграция

Определите фактически выбранный driver. Сохраните типы и правила отсутствующего ключа до записи в новый слой.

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

Экспортируйте одну запись из SQLite и из браузерного драйвера и сравните.

### Наблюдение и восстановление

Сделайте начальное состояние загрузки и оповещайте UI после завершения записи. Разведите runtime кеш и долговечное состояние.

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

Запустите без сети и восстановите состояние после перезапуска.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте обновление с пользовательскими данными, повтор импорта и разные платформенные драйверы.

## Что поддерживается в FFCrate

Двоичный формат старого драйвера зависит от платформы. Проверьте копию данных перед переключением.

[Документация FFCrate](/ru/libraries/storage-options/) · [Первоисточник](https://github.com/ionic-team/ionic-storage)
