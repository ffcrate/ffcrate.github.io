# Твердые примитивы FFCrate

Библиотека · Нужен адаптер

1 580 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/solidjs-community/solid-primitives)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect, cleanup и Store |

## Как перенести

Выделите используемые браузерные примитивы. Подписки и обработчики сети подключите к владельцу сцены, чистые вычисления перенесите в memo.

### Примитивы измерения и resize

Для оконной раскладки используйте измерение рабочей области. Элементные размеры наблюдайте в соответствующем layout хоста.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**Что проверить**

Смените размер окна дважды и проверьте выбор компактного режима.

[Документация к примеру](/ru/libraries/hooks/#api)

### Storage, события и scope

Выберите нужные lifecycle примитивы и перенесите подписку вместе с очисткой. Запись персистентных настроек оформите отдельным действием.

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

Уберите компонент и повторите внешнее событие.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте очистку при уходе с маршрута, повторную подписку и поведение в SSR.

## Что поддерживается в FFCrate

Источники, завязанные на браузерные API, сверяйте по хостам и переносите отдельно.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://primitives.solidjs.community/)
