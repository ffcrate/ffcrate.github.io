# Jetpack Compose — FFCrate

UI-тулкит · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Node, View и функции контента |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## Как перенести

Перенесите composables, Modifier layout/input semantics и rememberSaveable в Node, GestureDetector, хуки и явный сохранённый снимок. Проверьте деревья flat, LazyColumn и nested scrolling по отдельности.

### Composable и slots

Передайте входы как Rust-значения. Для slot-компонента принимайте ребёнка; сохраняйте ID списка из модели.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Что проверить**

Сравните подстановку двух разных строк.

### Recomposition, remember и effects

Имена хуков задают слоты. Эффекты проводят внешнюю работу по commit, зависимости нужны для перерегистрации.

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

Проверьте пересоздание с новым ключом и жизненный цикл эффекта.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сверьте доставку TalkBack, RTL и Android Back после рекомпозиции и поворота.

## Что поддерживается в FFCrate

AndroidView и встроенные поверхности нуждаются в нативном адаптере. Compose Runtime не исполняется.

[Документация FFCrate](/ru/libraries/layout/) · [Первоисточник](https://developer.android.com/compose)
