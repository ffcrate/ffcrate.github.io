# Веб-хост

Генерируйте семантический HTML, обрабатывайте ввод в сессии Rust/Wasm и открывайте общедоступные маршруты офлайн.

Платформы — Web.

Rust генерирует первый HTML и вычисляет изменения DOM при следующих действиях. Во время гидратации браузер подключается к существующему DOM и сохраняет совпадающие ключи узлов.

Статический экспорт включает HTML маршрутов, Wasm, манифест веб-приложения и service worker. Рабочий вариант можно открыть в веб-Storybook.

## Быстрый старт

Rust wasm32-unknown-unknown · из корня репозитория

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Откройте /counter/ на localhost:4387. Страница отдаёт HTML и подключает Rust/Wasm для обработки нажатий.

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={8.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            <Text wrap={true} text={html}/>
        </Column>
    }
}
```

## Rust API

### Рендер и патчи

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) — Строит HTML из дерева.
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) — Вычисляет изменения относительно предыдущего DOM.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) — Подхватывает серверный HTML на клиенте.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) — Меняет активный маршрут в сессии.

### HTML и экспорт

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html) — Формирует оболочку сессии Storybook для заданного пути.
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html) — Перечисляет маршруты статического экспорта.

## Ограничения

- Service worker требует HTTPS или loopback. Статический экспорт заранее включает известные маршруты. Для серверных параметров запускайте встроенный сервер Storybook или подключите сервер своего приложения.
