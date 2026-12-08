# Swift Package Manager — FFCrate

Инструмент · Нужен адаптер

10 258 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/swiftlang/swift-package-manager)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Package.swift, targets, products` | Cargo packages, features и профили |
| `binaryTarget, resources, swift build` | ffcrate-pack и проверяемый release |

## Как перенести

Разделите Swift targets, ресурсы и платформенные флаги. Общие Rust модули разместите в Cargo workspace, Swift-хост оставьте владельцем entitlements и сборки его Xcode targets.

### Targets, продукты и features

Для каждой цели решите, остаётся ли нативный Swift host или переходит в Rust. Перенесите scope ресурсов и тип выходного артефакта.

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

Проверьте пакет нужного target, версию и наличие ресурсов.

### Артефакты и подпись

CI должен выпускать Cargo-бинарник и при необходимости оболочку платформы. Сохраните подпись и версию приложения в выходных файлах.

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

Выполните чистую установку из нового артефакта.

[Документация к примеру](/ru/libraries/pack/)

## Проверка результата

Проверьте Xcode archive с правильной архитектурой, символами, build number и resource paths.

## Что поддерживается в FFCrate

Пакеты Swift подключаются в хостовой обвязке проекта. Внешних runtime зависимостей в релизном графе FFCrate нет.

[Документация FFCrate](/ru/guides/project-structure/) · [Первоисточник](https://www.swift.org/package-manager/)
