# Slint Interpreter — FFCrate

Библиотека · Нужно добавить

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | view!, Scene и compile-time layout |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## Как перенести

Зафиксируйте возможность загрузки пользовательских .slint файлов. Скомпилируйте интерфейс в Rust и при разработке используйте замены сцен Fast Refresh. При runtime-сценарии ограничьте входы предметной схемой.

### Загрузка UI и связывание свойств

Извлеките структуру, binding и callback из .slint в типизированный Rust. Динамически загружаемые экраны оценивайте отдельно по контракту.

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

Сравните input property и callback исходной сцены.

### Рабочий цикл редактирования

Перенесите live-preview в dev-цикл на тех же fixtures. Для runtime-конфигурации выбирайте поддерживаемую модель данных вместо программного текста.

`fast_refresh.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

**Что проверить**

Измените подпись и проверьте, сохранилось ли состояние в отладочной сцене.

[Документация к примеру](/ru/libraries/fast-refresh/)

## Проверка результата

Проверьте отказ неизвестному варианту, сохранение state при refresh и разрешённые формы динамических данных.

## Что поддерживается в FFCrate

FFCrate не содержит интерпретатора декларативного UI для пользовательских файлов.

[Документация FFCrate](/ru/libraries/fast-refresh/) · [Первоисточник](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
