# Таури - FFCrate

Определите, какое содержимое оставить в WebView, и сопоставьте команды, которые вызывают Rust-хост.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | Scene и WindowSpec, ffcrate-webview |
| `invoke, #[tauri::command], managed State` | Action, Services, проверяемые сообщения |
| `Tauri plugin, permissions` | системные пакеты и Request/Reply |
| `Tauri Store, appDataDir` | Store, ffcrate-files, версионированный импорт |
| `tauri build, updater, plugin store` | ffcrate-pack, подписанный OTA-индекс |

## Как перенести

Перенесите один экран на тех же входных данных.

### WebView, окно и UI

Выберите сценарии, которые можно выразить общими узлами. Для HTML-поверхности с важными браузерными API выделите WebView.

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

Проверьте обычные окна, доступность и отдельную встроенную страницу.

[Документация к примеру](/ru/libraries/desktop/)

### Команды, state и capabilities

Compare the Rust operation registered with the host. Both return an order label for a positive ID and an error for zero.

```rust
#[tauri::command]
fn open_order(id: u64) -> Result<String, String> {
    if id == 0 { return Err("Invalid order".into()); }
    Ok(format!("Order {id}"))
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

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### Плагины и нативные запросы

Отметьте операцию, поддерживаемые хосты и требуемые разрешения. Выберите замену на сценарий, включая отмену диалога.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Что проверить**

Проверьте недоступный capability и возврат после системного действия.

### Store, settings и пользовательские данные

Снимите экспорт ключей, оставьте нужные значения в старом хранилище до проверки. Новый формат версионируйте.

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

Проверьте неизвестную версию, повтор импорта и значение с Unicode.

### Упаковка и подпись обновлений

Разделите идентификатор приложения, ключи подписи и обычный выпуск. Сохраните штатный путь восстановления для повреждённого артефакта.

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

Проверьте два зеркала, неправильную подпись и откат.

[Документация к примеру](/ru/libraries/ota/)

113 498 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/tauri-apps/tauri)

## Сравнение с FFCrate

### Окно и граница UI

#### `Tauri`

Tauri связывает веб-интерфейс в системном WebView с Rust-командами.

[Документация](https://v2.tauri.app/concept/architecture/)

#### FFCrate

Опишите интерфейс FFCrate и доменную модель общими Rust-типами для нативного Canvas. Встроенный WebView доступен для изолированных веб-экранов.

[Документация FFCrate](/ru/libraries/desktop/)

### Обновление приложения

#### `Tauri`

Tauri updater проверяет подпись артефакта и использует платформенные пакеты.

[Документация](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate проверяет подписанный индекс и пакет, может выбрать самую новую версию из нескольких зеркал. GitHub Releases или Pages подходят как раздача файлов.

[Документация FFCrate](/ru/libraries/ota/)

## Исходное поведение

Перечислите invoke, capabilities, окна, команды плагинов, протокол файлов и IPC. Определите, что нужно от Linux, desktop и мобильного хоста.

## Перенос представления

Выберите нативное окно FFCrate или веб-маршрут. Встройте HTML-зависимый участок как WebView с явным RPC. Переведите остальные окна в Application и WindowCommand.

## Данные и хост

Переиспользуйте Rust-команды через сервисы и сократите IPC-грань. Права ограничьте на уровне API, сохраните папки пользователя, форматы и подпись пакета.

## Сравнение двух версий

Для каждого окна проверьте drag/drop, закрытие, deep links, несовпадение версии RPC и модель безопасности WebView.

[Документация](https://v2.tauri.app/concept/architecture/)

## Библиотеки и инструменты

- [Команды Таури / WebView](/ru/migrate/tauri/tauri/index.md)
- [драматург](/ru/migrate/tauri/playwright/index.md)
- [Диалог Таури](/ru/migrate/tauri/tauri-dialog/index.md)
- [Обновление Tauri](/ru/migrate/tauri/tauri-updater/index.md)
- [Tauri Shell / коляски](/ru/migrate/tauri/tauri-plugin-shell/index.md)
- [Магазин Таури](/ru/migrate/tauri/tauri-store/index.md)
