# Диалог Таури - FFCrate

Библиотека · Частичное покрытие

1 595 452 загрузок npm · @tauri-apps/plugin-dialog за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers и типизированный Request |
| `save, ask, confirm` | системный пикер, Dialog, staged file |

## Как перенести

Сопоставьте open/save, типы документов, множественный выбор и источник стандартной папки. Привяжите полученный файл к сцене через типизированный результат.

### Выбор открываемого файла

Укажите тип выбираемого ресурса и фильтры по OS. Результат отмены обработайте отдельно от недоступной функции.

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

Проверьте выбор, отмену и недоступность pickers на хосте.

### Сохранение и подтверждение

Сохраните понятное имя, проверку расширения и запрос на замену. Публикуйте уже проверенное содержимое с учётом правил ОС.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**Что проверить**

Проверьте отказ от перезаписи и сохранение в недоступную папку.

## Проверка результата

Проверьте отмену, выбор нескольких файлов и запись после явного выбора пути.

## Что поддерживается в FFCrate

Доступ к файлу и системные разрешения зависят от платформы.

[Документация FFCrate](/ru/api/#ffcrate-pickers) · [Первоисточник](https://v2.tauri.app/plugin/dialog/)
