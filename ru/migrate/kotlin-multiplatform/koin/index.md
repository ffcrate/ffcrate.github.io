# Обсуждение FFCrate

Библиотека · Можно перенести

10 032 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/InsertKoinIO/koin)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `module, single, factory` | Services, traits и владельцы срока жизни |
| `main scope, scoped, test module` | provide_services и изолированные fixtures |

## Как перенести

Сопоставьте single/factory/scope. Пользуйтесь Services::scope для override и собственными конструкторами для фабрик. Один раз задайте композицию процесса и зависимости тестов.

### Модули и типизированные зависимости

Сопоставьте интерфейс в Kotlin с Rust trait. Для factory явно создавайте объект при построении нужного scope.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Что проверить**

Подмените адаптер в тестовой области и вернитесь к исходному.

[Документация к примеру](/ru/libraries/hooks/#api)

### Scoped instances и тест

Область экрана через provide_services содержит только локальные изменения, остальные привязки наследуются.

**Что проверить**

Проверьте, что после выхода из области возвращается исходный сервис.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте разный экземпляр для двух окон, override в дочернем дереве и отсутствие циклического блока при запуске.

## Что поддерживается в FFCrate

Автосканирование и контейнерный lifecycle Koin не переносятся.

[Документация FFCrate](/ru/guides/architecture/) · [Первоисточник](https://insert-koin.io/docs/reference/introduction/)
