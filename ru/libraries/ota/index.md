# Обновления OTA

Проверьте зеркала HTTPS и установите самый новый совместимый релиз после проверки подписи пакета.

Платформы — macOS · Windows.

Обновлятор проверяет подписанный индекс релизов, совместимость и хеш файла. Разместите индекс и пакет в GitHub Releases, GitHub Pages или на другом HTTPS-зеркале.

На компьютере обновляется весь пакет с системной подписью. Поддерживаются PKG для macOS и MSIX для Windows.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В Updates нажмите Check for updates, затем Download and verify. Встроенный тестовый режим проверяет подпись на локальной фикстуре.

## JSX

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

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view};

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
            <Text text={status}/>
            <Button key={check} action={check} label="Check fixture"/>
        </Column>
    }
}
```

## Rust API

### Конфигурация и проверка

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) — Приложение, канал, версия, зеркала и закреплённые ключи.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) — Проверяет индексы и выбирает версию.
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) — Результаты зеркал и совместимое предложение.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) — Сравнимая версия релиза.

### Пакет и установка

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) — Скачивает пакет и проверяет подписанные метаданные.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) — Проверяет уже вложенный пакет установщика.
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html) — Проверенный пакет перед системной установкой.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) — Этапы установки, которые можно показать в UI.

## Ограничения

- macOS устанавливает системный PKG, Windows регистрирует MSIX. Подпись OTA и подпись нативного установочного пакета участвуют в разных проверках.
