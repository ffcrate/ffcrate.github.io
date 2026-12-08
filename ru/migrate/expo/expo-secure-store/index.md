# Экспо SecureStore FFCrate

Библиотека · Частичное покрытие

12 116 240 загрузок npm · expo-secure-store за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets и локальная авторизация |
| `keychainService, access groups, backup` | переезд внутри разрешённого хранилища |

## Как перенести

Логические имена и ограничения ключей перенесите в ffcrate-secrets. Для старых записей организуйте проверяемую миграцию в версии, имеющей тот же доступ к Keychain или Keystore.

### Ключи и политика доступа

Сопоставьте namespace, ключ и хост. Проверьте доступность системного vault и повторную авторизацию по контракту.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Что проверить**

Проверьте недоступный vault, отмену биометрии и удаление ключа.

### Переход между версиями keychain/key store

Экспортируйте только версию и признак состояния. Секреты перемещайте через внутренний API в приложении с нужным доступом или запросите повторный вход.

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

Проверьте апгрейд с сохранённой сессией и отказ при недоступном ключе.

## Проверка результата

Проверьте переустановку, обновление, изменение биометрии и отсутствие экспорта секретов в обычное хранилище.

## Что поддерживается в FFCrate

Keychain groups и Android aliases зависят от идентичности приложения. В браузере не обещана та же модель безопасности.

[Документация FFCrate](/ru/api/#ffcrate-secrets) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/securestore/)
