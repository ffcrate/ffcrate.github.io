# Обсуждение FFCrate

Библиотека · Частичное покрытие

1 828 звёзд GitHub · Sentry for React Native на 2026-12-04. [Источник показателя](https://github.com/getsentry/sentry-react-native)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `breadcrumbs, release, environment` | Journal, метаданные сборки и граница экспорта |
| `captureException, beforeSend, symbolication` | локальный отчёт, фильтр и export boundary |

## Как перенести

Перенесите breadcrumbs и идентификатор сборки в локальный Journal, включите сбор под нужные платформенные события. Экспорт и серверную символикацию подключите на границе продукта.

### События, журнал и версия

Определите схему локальных событий и способ символизации по версии. Агрегацию и уведомления оставьте в интеграции с выбранным сервисом.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**Что проверить**

Убедитесь, что запись из новой версии сопоставляется нужной сборке.

### Ошибки, приватность и выгрузка

Сохраняйте тип события, состояние и доступную ссылку на сборку. Фильтруйте значения до записи и отправляйте по явному контракту.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Создайте тестовый сбой, поднимите отчёт после перезапуска и сравните маскирование полей.

## Проверка результата

Зафиксируйте падение тестового процесса, проверьте восстановление журнала и соответствие символов версии сборки.

## Что поддерживается в FFCrate

В FFCrate есть локальная диагностика. Сервис агрегации, символизация и трассировка между сервисами остаются внешним контуром.

[Документация FFCrate](/ru/api/#ffcrate-diagnostics) · [Первоисточник](https://docs.sentry.io/platforms/react-native/)
