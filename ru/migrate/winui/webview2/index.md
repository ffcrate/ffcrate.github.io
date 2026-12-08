# Microsoft Edge WebView2 — FFCrate

SDK · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | WebView bridge и типизированный payload |

## Как перенести

Перенесите FFI к WebView2, origin, injected scripts и message schema на уровень схемы приложения. При встраивании в FFCrate включите соответствующую платформенную фичу.

### Встроенные страницы и origin

Проверьте конфигурацию WebView2 и доступность runtime на Windows. Отдельно укажите допустимые адреса внутри вкладки.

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

Сравните разрешённый адрес, неизвестный redirect и отсутствие компонента.

### Сообщения и нативные команды

Сохраните проверку источника сообщения до декодирования. К набору типизированных действий добавьте отказ неизвестному запросу.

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

Отклоните событие от чужого origin и обратите штатный ответ в UI.

## Проверка результата

Проверьте новый профиль пользователя, URL allowlist, кросс-origin сообщения и обработку отсутствия runtime.

## Что поддерживается в FFCrate

WebView2 использует системную среду на Windows. Полноценный браузер не входит в бинарник FFCrate.

[Документация FFCrate](/ru/api/#ffcrate-webview) · [Первоисточник](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
