# Fast Refresh

Перезагружайте совместимую сцену на Rust в отладочной сборке, сохраняя состояние нативного хоста.

Платформы — macOS · Windows.

Хост разработки следит за пакетом сцены и пересобирает его инкрементально. Он загружает новый модуль после проверки ABI.

Сохраняйте совместимые ключи и типы состояния при изменении вида или обработчика. Если меняется сам хост или ABI сцены, пересоберите хост.

## Быстрый старт

macOS или Windows · debug-профиль

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В нативном хосте оставьте текст в поле, затем измените подпись в apps/storybook/scene. Следующая рабочая сборка заменит сцену.

## JSX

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

## использование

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

    view! { <Column gap={8.0}>
        <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
        <Button key={replace} action={replace} label="Switch view version"/>
    </Column> }
}
```

## Rust API

### Хост и подключение

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) — Регистрирует пути, за которыми нужно следить при разработке.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) — Подменяет реализацию сцены при готовой совместимой сборке.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) — Экспортирует входную точку сменного модуля.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) — Даёт хосту возможность принять обновление сцены.

## Ограничения

- После изменения ABI, типов хоста или нативных ресурсов хост нужно пересобрать. Локальные эффекты выгружаются и регистрируются снова после успешной замены сцены.
