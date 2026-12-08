# Выставка AuthSession FFCrate

Библиотека · Можно перенести

2 826 838 загрузок npm · expo-auth-session за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin, Client, зарегистрированный URL |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## Как перенести

Сопоставьте получение callback и обмен кода на существующем backend, настройте redirect URI, PKCE и state в ffcrate-auth-session, зарегистрируйте deep link и персистентные one-shot возвраты.

### Параметры запроса и браузер

Задайте redirect URI и OAuth клиент отдельно для платформы. Запуск браузерной сессии проверяйте как системную возможность.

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

Проверьте URL на целевых хостах и отмену входа пользователем.

### State, PKCE и холодный возврат

Проверьте исходную сессию и срок жизни. Обмен кода выполняйте отдельно, а обработанный callback сохраняйте как уже потреблённый.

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

Повторите callback, сравните неверный state и истёкшее время жизни.

## Проверка результата

Проверьте cancel, неверный state, повтор callback после рестарта и правильный routing из браузера.

## Что поддерживается в FFCrate

Провайдер и обмен кода на токен остаются за прикладным контрактом.

[Документация FFCrate](/ru/api/#ffcrate-auth-session) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/auth-session/)
