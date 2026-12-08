# Авторизованный_handler FFCrate

Библиотека · Частичное покрытие

2 174 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/Baseflow/flutter-permission-handler)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | типизированные результаты и capabilities |
| `openAppSettings, manifest keys` | BuildProperties и обновление состояния хоста |

## Как перенести

Сопоставьте виды разрешений со снимками и запросами через системный пакет FFCrate. Вынесите тексты обоснования и декларации в настройки каждого приложения.

### Статусы, проверка и запрос

Различайте разрешение, доступность операции и необходимость действия в настройках ОС. Статус хоста сопоставьте с интерфейсом.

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

Смоделируйте denied, unavailable и повторный запрос.

### Манифест и возврат из настроек

Сверьте обязательные декларации и повторно прочитайте статус при возврате. Снимите наблюдение при удалении экрана.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Что проверить**

Измените разрешение в настройках и вернитесь к форме.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте первый запрос, отказ, ограниченный доступ и повторный вход после изменения разрешения в настройках.

## Что поддерживается в FFCrate

Права зависят от хоста и версии ОС. Сверьте нужные системные манифесты.

[Документация FFCrate](/ru/api/#ffcrate-system) · [Первоисточник](https://pub.dev/packages/permission_handler)
