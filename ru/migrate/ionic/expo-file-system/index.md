# Экспо FileSystem FFCrate

Библиотека · Частичное покрытие

17 230 652 загрузок npm · expo-file-system за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files, тип каталога и staged write |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer, HTTP Range, журнал |

## Как перенести

Возьмите ffcrate-files для путей, ffcrate-blob для сегментов и ffcrate-transfer для докачки. На каждой ОС разделите private, cache, shared и импорт из share sheet.

### Пути и записи File/FileSystem

Отделите документы, кеш и временные файлы. Сохраняйте staging в каталоге назначения, чтобы атомарная публикация работала в пределах файловой системы.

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

Сымитируйте ошибку валидации и убедитесь, что конечный файл не изменился.

### Загрузка, пауза и возобновление

Сохраните ID загрузки и проверьте ETag/Range перед докачкой. Блокирующий transport не вызывайте при построении UI.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Что проверить**

Перезапустите на середине загрузки и проверьте итоговый хеш.

## Проверка результата

Проверьте отмену, валидаторы кеша, SHA-256 и возобновление после перезапуска, отдельно протестируйте системные URI.

## Что поддерживается в FFCrate

На Web используется модель браузера и сохранения загрузок. Локальные пути и SAF URI ведут себя по-разному.

[Документация FFCrate](/ru/api/#ffcrate-files) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/filesystem/)
