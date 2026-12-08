# Электрон FFCrate

Проследите запросы рендерера через preload и IPC перед переносом первого окна.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | WindowSpec, сцена и WebView |
| `main, renderer, preload, ipcMain.handle` | типизированные Action и граница WebView |
| React, Vue или DOM в renderer | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files, Store, проверка схемы |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## Как перенести

Перенесите один экран на тех же входных данных.

### BrowserWindow и окно приложения

Выделите окна, состояние и своё меню. Контент, который зависит от Chromium, сначала оставьте в изолированном WebView.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Что проверить**

Откройте второе окно и проверьте тему, размеры и области фокуса.

[Документация к примеру](/ru/libraries/desktop/)

### IPC, preload и команды

Сравните операцию после проверки отправителя и чтения параметров хостом. Передавайте обеим версиям неотрицательное целое число.

```javascript
function openOrder(id) {
  if (id === 0) throw new Error("Invalid order");
  return `Order ${id}`;
}
```

`validated_order.rs`

```rust
fn open_order(id: u64) -> Result<String, &'static str> {
    (id > 0)
        .then(|| format!("Order {id}"))
        .ok_or("Invalid order")
}
```

**Что проверить**

Вызовите операцию с 42 и 0. Проверьте подпись заказа и ошибку.

### Перенос renderer-компонентов

Подберите руководство по исходному UI, перенесите один маршрут. Сохраните разрешения и работающие обработчики main process до замены соответствующей границы.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Что проверить**

Проверьте тот же экран на macOS/Windows с клавиатурой и темой.

### Файлы, разделение прав и настройки

Скопируйте данные приложения через версионированный формат. Секреты и настройки пользователя переносите разными адаптерами.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Что проверить**

Проверьте запуск без файла настроек, несовместимую версию и миграцию пользователя.

### Пакет, установщик и autoUpdater

Соберите portable и нужный установщик, проверьте системную подпись и путь пользовательских данных. Автообновление подключите после установочных тестов.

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

Выполните чистую установку, затем обновление со старого выпуска.

[Документация к примеру](/ru/libraries/pack/)

124 287 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/electron/electron)

## Сравнение с FFCrate

### Хост приложения

#### `Electron`

Electron отделяет main, preload и renderer и поставляет среду Chromium.

[Документация](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

Нативное окно FFCrate рисует Rust-дерево средствами хоста. Логику сцены и платформенные команды можно связать напрямую или через типизированный интерфейс.

[Документация FFCrate](/ru/libraries/desktop/)

### Доставка desktop-версий

#### `Electron`

Electron использует свой инструментальный набор упаковки для артефактов и установщиков.

[Документация](https://www.electron.build/)

#### FFCrate

FFCrate собирает portable, online и offline варианты из одного проекта. Упаковщик и экран установки построены на собственном SDK.

[Документация FFCrate](/ru/libraries/pack/)

## Исходное поведение

Инвентаризируйте main/preload/renderer, BrowserWindow, IPC, меню, push и файловые права. Зафиксируйте хранилища и существующий канал обновлений.

## Перенос представления

Замените BrowserWindow нативным окном FFCrate, снаружи сохраните выбор файлов/системные события. Перенесите один маршрут. Содержимое с DOM API оставьте в изолированном WebView.

## Данные и хост

Выделите строго типизированную границу команд. Конвертируйте пользовательское хранилище под копией профиля. Подпись и auto-update мигрируйте отдельным релизом с путём отката.

## Сравнение двух версий

Проверьте второй экземпляр, OS open-file, ссылки, а также перезапуск, установку и сохранение пользовательского профиля.

[Документация](https://www.electronjs.org/docs/latest/tutorial/process-model)

## Библиотеки и инструменты

- [драматург](/ru/migrate/electron/playwright/index.md)
- [electron-builder](/ru/migrate/electron/electron-builder/index.md)
- [electron-store](/ru/migrate/electron/electron-store/index.md)
- [electron-log](/ru/migrate/electron/electron-log/index.md)
- [Обновление Tauri](/ru/migrate/electron/tauri-updater/index.md)
