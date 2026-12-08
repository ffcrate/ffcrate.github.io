# Обновления Expo / EAS → FFCrate

Библиотека · Частичное покрытие

7 826 952 загрузок npm · expo-updates за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `updates.url, runtimeVersion, channel` | подписанный пакет, индекс и совместимость |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | проверка релиза и канал поставки |

## Как перенести

Для macOS и Windows опубликуйте подписанный настольный пакет и индекс релизов. Для мобильных нативных сборок используйте поддерживаемый канал распространения.

### Каналы, версии и индекс

Для каждого хоста определите версию пакета и зеркало. Отдельно храните контракт данных, который переживает обновление.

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

Подайте недоступное зеркало и чужую подпись.

[Документация к примеру](/ru/libraries/ota/)

### Публикация, установка и откат

Разделите desktop пакет и мобильный выпуск. Подготовьте версию, артефакт, восстановление и проверку схемы при откате.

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

Возврат к предыдущему выпуску должен открыть созданные ранее данные.

## Проверка результата

Установите предыдущий релиз и отключите одно зеркало. Проверьте отказ при неверной подписи и убедитесь, что после сбоя установки прежнее приложение и данные доступны.

## Что поддерживается в FFCrate

EAS Update выбирает обновление, совместимое с версией рантайма. FFCrate на компьютере устанавливает подписанный пакет. Задайте правила развёртывания на основе версий пакетов.

[Документация FFCrate](/ru/libraries/ota/) · [Первоисточник](https://docs.expo.dev/eas-update/introduction/)
