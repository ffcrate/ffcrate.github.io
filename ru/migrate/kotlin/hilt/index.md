# Кинжал / Хилт FFCrate

Библиотека · Нужен адаптер

17 689 звёзд GitHub · Dagger на 2026-12-04. [Источник показателя](https://github.com/google/dagger)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Module, @Binds, @Qualifier` | Services, Rust trait или новый тип |
| `@AndroidEntryPoint, @TestInstallIn` | композиция хоста и provide_services |

## Как перенести

Переведите module/bindings, scoped singletons и qualifiers в конструкторы и типизированный Services. Android Activity/Service хранит зависимости платформенного моста.

### Bindings, scopes и qualifiers

Сведите binding к Rust-типу, а неоднозначные экземпляры разделите новыми типами. Укажите область приложения или экрана.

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

Рабочий и тестовый экземпляр разрешаются в своих областях.

[Документация к примеру](/ru/libraries/hooks/#api)

### Компоненты и тестовые подмены

Хост создаёт корневую область. Экран получает только требуемые порты, тест подменяет один порт через дочерний scope.

**Что проверить**

Прогоните сцену с недоступным сервисом и с fixture.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте test override, ошибку отсутствующего сервиса, несколько window scope и пересоздание Activity.

## Что поддерживается в FFCrate

Аннотации и граф Dagger автоматически не компилируются для Rust.

[Документация FFCrate](/ru/guides/architecture/) · [Первоисточник](https://dagger.dev/hilt/)
