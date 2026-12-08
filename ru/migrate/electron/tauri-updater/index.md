# Обновление Tauri FFCrate

Библиотека · Частичное покрытие

1 521 216 загрузок npm · @tauri-apps/plugin-updater за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota, зеркала и подписанный пакет |
| `check, downloadAndInstall` | подготовка выпуска, установка и восстановление |

## Как перенести

Перенесите публичный ключ, release channels, политику версии и доступность зеркал в подписанный индекс FFCrate. Используйте отдельную цепочку первого переключения с Tauri на новый пакет.

### Метаданные, URL и проверка

Сформируйте новый индекс и ключ для выбранного канала. Имя версии и платформа должны совпадать с доступным артефактом.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**Что проверить**

Проверьте выбор между двумя зеркалами и плохую подпись.

[Документация к примеру](/ru/libraries/ota/)

### Установка, прогресс и fallback

Настройте политики отката и переход схемы отдельно от загрузки пакета. Показывайте ошибку при невозможности применить новую версию.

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

Остановите на середине загрузки и проверьте открытие старой версии.

## Проверка результата

Выполните нормальный upgrade, отказ подписи, сетевую ошибку и откат при перезапуске.

## Что поддерживается в FFCrate

Манифесты и схемы подписи отличаются. Обновление Linux требует существующего хоста.

[Документация FFCrate](/ru/libraries/ota/) · [Первоисточник](https://v2.tauri.app/plugin/updater/)
