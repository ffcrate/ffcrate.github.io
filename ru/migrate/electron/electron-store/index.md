# Электронный магазин FFCrate

Библиотека · Частичное покрытие

5 032 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/sindresorhus/electron-store)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `schema, defaults, migrations` | Store и проверка версии |
| `onDidChange, watch, clear` | внешний снимок и сигнал |

## Как перенести

Опишите schema/defaults и путь пользовательских данных. Скопируйте старый снимок, импортируйте записи с версией и переложите секреты в системное хранилище.

### Файл, schema и defaults

Сопоставьте текущую схему и missing/default. Новую версию публикуйте только после полного чтения и проверки.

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

Загрузите старый файл с пустым и пропущенным полями.

### Настройки в нескольких окнах

Публикуйте единый источник настроек для всех экземпляров. Операцию сброса запишите как отдельное действие.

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

Сбросьте настройки в одном окне и проверьте другое.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте импорт после прерванной записи, инкрементальную миграцию и обращение двух окон.

## Что поддерживается в FFCrate

Формат electron-store и механизм onDidChange не совпадают со Store FFCrate.

[Документация FFCrate](/ru/libraries/storage-options/) · [Первоисточник](https://github.com/sindresorhus/electron-store)
