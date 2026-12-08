# Конденсатор FFCrate

UI-тулкит · Нужен адаптер

17 215 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/ionic-team/capacitor)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | модуль ОС, Request/Reply |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## Как перенести

Разберите плагины на разрешения, уведомления, файлы и системные возможности. Для каждого подберите пакет FFCrate или строго типизированную нативную границу и настройте манифесты хостов.

### Плагины, запросы и разрешения

Для каждого плагина перенесите метод, требуемые разрешения и поведение без реализации.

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

Вызовите метод на поддерживаемом устройстве и Web.

### Configuration, Activity и события

Свяжите подписку с окном или процессом, а полученное событие с доменной командой. Проверьте cold-start deep link.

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

Доставьте одно сообщение при холодном и тёплом запуске.

## Проверка результата

Воспроизведите permission denied, отсутствие capability, возврат в foreground и исторический deep link.

## Что поддерживается в FFCrate

Capacitor plugins и WebView bridge не запускаются в FFCrate.

[Документация FFCrate](/ru/api/#ffcrate-system) · [Первоисточник](https://capacitorjs.com/docs)
