# Электронный журнал FFCrate

Библиотека · Частичное покрытие

1 478 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/megahertz/electron-log)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `log.transports.file, log.level` | локальный Journal и ID сборки |
| `main/renderer logs, scope` | диагностика хоста и типизированный экспорт |

## Как перенести

Выпишите контексты renderer/main, уровни и ротацию файлов. Перенесите события жизненного цикла в Journal и оставьте понятную пользователю команду получения диагностики.

### Записи, levels и версия

Сведите категории и поля к структурированным событиям. Сборку указывайте явным полем, чтобы связать журнал с символами.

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

Сравните новую запись, перезапуск и версию артефакта.

### Сбор и экспорт отчёта

Метки окна и процесса сохраняйте в журнале. Выгрузку отправляйте по явной команде после фильтрации полей.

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

Проверьте локальный отчёт из двух окон и скрытие чувствительных полей.

## Проверка результата

Проверьте сохранение последних событий после аварийного завершения и отсутствие секретов в экспортируемых полях.

## Что поддерживается в FFCrate

Сервер агрегации и прикладные контексты логирования остаются частью приложения.

[Документация FFCrate](/ru/api/#ffcrate-diagnostics) · [Первоисточник](https://github.com/megahertz/electron-log)
