# Композиция Multiplatform → FFCrate

UI-тулкит · Частичное покрытие

19 513 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/JetBrains/compose-multiplatform)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## Как перенести

Перенесите composables, Modifier, remember и CompositionLocal по схеме, отдельно прогоните доступность. Сложные общие релизы разбейте по целевым хостам.

### Composable, Modifier и тема

Перенесите параметры раскладки и порядок модификаторов измерения. Семантические цвета используйте как токены приложения на всех хостах.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Что проверить**

Сравните размеры и шрифт на Android и desktop.

[Документация к примеру](/ru/libraries/layout/)

### State и side effects

Сделайте ключи состояния явными. В эффекте освобождайте ресурсы при смене зависимостей.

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

Перестройте карточку, потом удалите её и проверьте cleanup.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сверьте constraints, layout direction, анимацию и модель жизненного цикла Android, iOS и Web.

## Что поддерживается в FFCrate

Compose runtime, Skiko и Kotlin Native не встраиваются в Rust-дерево автоматически.

[Документация FFCrate](/ru/libraries/layout/) · [Первоисточник](https://www.jetbrains.com/compose-multiplatform/)
