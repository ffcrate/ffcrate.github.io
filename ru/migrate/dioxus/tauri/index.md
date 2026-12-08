# Команды Tauri / WebView → FFCrate

API и стандарты · Нужен адаптер

113 498 звёзд GitHub · Tauri на 2026-12-04. [Источник показателя](https://github.com/tauri-apps/tauri)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `invoke, command, tauri::State` | явная команда и Services |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## Как перенести

Разделите окно, инвокацию, origin и обработчики пути. Изолированную страницу оставьте системному WebView и создайте версионированный протокол сообщений.

### Invoke, типы команд и state

Сохраните узкий набор разрешённых сообщений. Сервисы Rust внедряйте у хоста, а сериализацию WebView проверяйте на границе.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Отвергните произвольный payload и выполните штатный.

### Веб-окно и системные интерфейсы

Экран с готовым Rust деревом откройте в UI-хосте. Для остальных WebView настройте права и сообщения по происхождению.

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

Проверьте запрос неизвестной операции и окно без нужного capability.

## Проверка результата

Проверьте запрещённый origin, неизвестную команду и закрытие WebView при активном запросе.

## Что поддерживается в FFCrate

Tauri capabilities и invoke ABI не импортируются. Windows-сборке WebView2 нужна поддерживаемая системная среда.

[Документация FFCrate](/ru/api/#ffcrate-webview) · [Первоисточник](https://v2.tauri.app/concept/architecture/)
