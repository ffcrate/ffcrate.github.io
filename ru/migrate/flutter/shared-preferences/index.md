# Shared_preferences → FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `getString, getBool, setInt` | Store и ключи версии |
| `reload, SharedPreferencesAsync` | подписка на снимок и пересчёт |

## Как перенести

Выгрузите ключи и типы в переходном релизе. Импортируйте в типизированный Store и храните версию миграции. Секреты и большие данные вынесите из preferences.

### Ключи и типы

Выпишите default и тип ключа. Наличие ключа и его false/0 — разные состояния при чтении старых данных.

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

Проверьте новый профиль без ключей и обновление с false/0.

### Согласованность снимка

Для нескольких владельцев синхронизируйте чтение после записи. Отдавайте наблюдателям один снимок версии.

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

Обновите настройку из другого окна и проверьте обе сцены.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте старую версию файла, values по умолчанию, параллельный доступ и повторный импорт после аварии.

## Что поддерживается в FFCrate

Общий формат платформенного preferences не совместим со Store напрямую.

[Документация FFCrate](/ru/libraries/storage-options/) · [Первоисточник](https://pub.dev/packages/shared_preferences)
