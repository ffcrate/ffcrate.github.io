# Экспо-уведомления → FFCrate

Библиотека · Частичное покрытие

10 185 132 загрузок npm · expo-notifications за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications, разрешения хоста |
| `notification response, data.url` | DeepLinks и проверяемые сообщения |

## Как перенести

Сопоставьте локальное уведомление, подписки, категории действий и маршруты из payload. Для удалённой доставки выберите проводник каждого хоста и обновляйте токены на сервере.

### Разрешения и каналы

Привяжите канал, разрешение и обработку отказа к конкретной ОС. Сверьте платформенные записи манифеста.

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

На чистой установке отклоните разрешение, затем проверьте повтор.

### Открытие уведомления и payload

Преобразуйте payload в доменное действие. Проверяйте параметры до применения и обработайте один раз при холодном запуске.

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

Повторно доставьте одинаковое событие и проверьте отсутствие дублирования.

## Проверка результата

Проверьте разрешение, обновление token, нажатие после холодного старта и подавление дублей.

## Что поддерживается в FFCrate

Expo Push Service и его receipt API не входят в SDK FFCrate. APNs и Web Push требуют серверной конфигурации.

[Документация FFCrate](/ru/api/#ffcrate-notifications) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/notifications/)
