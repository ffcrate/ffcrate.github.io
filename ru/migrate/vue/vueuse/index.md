# VueUse → FFCrate

Библиотека · Нужен адаптер

22 403 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vueuse/vueuse)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions, use_viewport, меры хоста |
| `useEventListener, useStorage, useDebounceFn` | use_effect, Store, таймер приложения |

## Как перенести

Разделите composables на подписки хоста, вычисления и browser-only возможности. Для каждого useEventListener/useStorage/useMediaQuery задайте владельца, реализацию и fallback.

### Окно, вьюпорт и измерения

Для решений по рабочей области используйте размеры окна, для браузерных media features предусмотрите отдельный адаптер.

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

Проверьте пересчёт при resize без промежуточного отрицательного размера.

[Документация к примеру](/ru/libraries/hooks/#api)

### Медиа, события и очистка

Перенесите нужные composables по их сроку жизни. Регистрацию событий снимайте через cleanup; debounce отменяйте при размонтировании.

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

Закройте экран до срабатывания таймера и проверьте отсутствие эффекта.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте подписку при повторном входе, очистку, SSR без объектов window и неизвестные устройства.

## Что поддерживается в FFCrate

Утилиты VueUse по отдельности сопоставляются с hook, системным модулем или собственным кодом.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://vueuse.org/guide/)
