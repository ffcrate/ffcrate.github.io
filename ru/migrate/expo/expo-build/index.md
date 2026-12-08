# EAS Build / Submit / Workflows → FFCrate

Сервис · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `eas.json, Build Profiles` | Cargo profile, BuildProperties, системная подпись |
| `EAS Submit, Workflows` | ffcrate-pack и команды CI |

## Как перенести

Перенесите переменные и артефакты каждого eas.json профиля в CI. Соберите release с Cargo, параметры мобильного хоста задайте в манифестах и подпишите средствами платформ.

### Профили и зависимости

Перенесите профиль сборки в явные наборы platform/signing/features. Установочные артефакты проверяйте отдельно по хосту.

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

Сверьте собранный пакет с выбранной платформой и версией.

### Выходные пакеты и CI

Соберите dev/release отдельными шагами, подпишите и передайте в платформенный канал. Проверьте online/offline/portable на чистой машине.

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

Сравните размер и состав артефактов и установку без сети.

[Документация к примеру](/ru/libraries/pack/)

## Проверка результата

Установите артефакт на чистую машину, проверьте второй билд поверх первого и сравните содержимое offline/online/portable.

## Что поддерживается в FFCrate

Упаковка и локальные инструменты есть. Сервис ферм сборки, подача в сторы и release workflows настраиваются отдельно.

[Документация FFCrate](/ru/libraries/pack/) · [Первоисточник](https://docs.expo.dev/build/introduction/)
