# Электрон-строитель FFCrate

Инструмент · Частичное покрытие

14 733 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/electron-userland/electron-builder)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | Bundle ID, подписанный пакет, OTA |

## Как перенести

Сопоставьте appId, signing identity, protocols, resources, installer hooks и автообновление. Соберите штатным пакетировщиком portable/online/offline и своей системой подписи.

### Установщик и portable

Сопоставьте архитектуры, пользователю оставьте ясный способ установки. Компоненты платформенной подписи собирайте вне UI.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Что проверить**

Проверьте файлы в offline и запуск на чистой машине.

[Документация к примеру](/ru/libraries/pack/)

### Подпись, application ID и обновления

Сохраните идентичность обновления либо предусмотрите переход данных. Проверьте matching version/platform на артефакте.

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

Установите предыдущую сборку и обновите её тем же ID.

## Проверка результата

Проверьте store/desktop пакет там, где поддерживается, первую установку, обновление и удаление.

## Что поддерживается в FFCrate

Electron target recipes, Linux и install hooks не импортируются.

[Документация FFCrate](/ru/libraries/pack/) · [Первоисточник](https://www.electron.build/)
