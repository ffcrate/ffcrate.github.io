# Экспо-печать FFCrate

Библиотека · Частичное покрытие

1 333 689 загрузок npm · expo-print за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | подготовка PDF и staged publish |

## Как перенести

Разделите генерацию документа, PDF preview и печать. Для уже готового PDF откройте системный диалог, экспорт HTML в PDF проверяйте отдельным серверным или платформенным путём.

### Печать PDF и документы

Перенесите источник как проверяемый Source, результат рассмотрите как системный ответ.

`print.rs`

```rust
#[cfg(feature = "document-services")]
use ffcrate::{
    print,
    system::{Reply, Request, Source, Status},
};

#[cfg(feature = "document-services")]
fn print_order(path: &str) -> Option<Request> {
    let document = Source::new(path)?;
    Some(print::pdf(52, &document, "Orders"))
}

#[cfg(feature = "document-services")]
fn print_result(reply: &Reply) -> &'static str {
    match reply.status {
        Status::Ready => "Print request accepted",
        Status::Cancelled => "Cancelled",
        _ => "Printing unavailable",
    }
}

#[cfg(feature = "document-services")]
fn print_command(path: &str) -> Option<ffcrate::WindowCommand> {
    Some(print_order(path)?.into())
}
```

**Что проверить**

Проверьте отмену системного диалога и PDF с несколькими страницами.

### HTML-вывод и временный файл

HTML-темплейт печати сохраните в подходящем генераторе PDF. Перед печатью сохраните временный файл и проверьте его целостность.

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

Сравните поля, разрывы страниц и загрузку картинок офлайн.

## Проверка результата

Проверьте A4 и letter, размер полей, отмену и отказ выбранного принтера.

## Что поддерживается в FFCrate

Универсальная браузерная верстка HTML в PDF не входит в ffcrate-print.

[Документация FFCrate](/ru/api/#ffcrate-print) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/print/)
