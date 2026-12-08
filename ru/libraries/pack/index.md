# Упаковщик

Упакуйте приложение как переносимый архив, небольшой сетевой установщик или полный офлайн-установщик.

Платформы — macOS · Windows.

Переносимый архив содержит приложение и ресурсы. Сетевой установщик скачивает подписанный пакет, а офлайн-установщик несёт этот пакет внутри.

Установщик показывает выбранный источник, загрузку, проверку и установку. Текст лицензии можно добавить, если он нужен для пакета.

## Быстрый старт

Из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

Справка показывает цели сборки, форматы поставки и параметры подписи. Пример ниже собирает portable без сети.

## JSX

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

## использование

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
            <Button key={change} action={change} label={name}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Rust API

### Форматы

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) — Online скачивает подготовленный пакет, offline содержит его внутри.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) — Конфигурация установщика, зеркал и подписи.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) — Разбирает конфигурацию из содержимого пакета.

### Подготовка установки

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) — Читает необязательный текст лицензии.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) — Проверяет встроенный пакет до установки.

## Ограничения

- Подписание нативных пакетов использует инструменты macOS или Windows. Portable собирается без размещения индекса на сервере.
