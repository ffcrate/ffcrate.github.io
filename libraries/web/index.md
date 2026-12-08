# Web host

Render semantic HTML, handle input with a Rust/Wasm session and serve public routes offline.

Platforms — Web.

Rust renders the initial HTML and calculates DOM changes from later actions. During hydration, the browser attaches to the existing DOM and keeps matching node keys.

The static export contains route HTML, Wasm, a web app manifest and a service worker. Open Web Storybook to see a working export.

## Quick start

Rust wasm32-unknown-unknown · from root repository

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Open /counter/ on localhost:4387. the page gives HTML and connects Rust/Wasm to process the clicks.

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

## Usage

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

### Render and Patchi

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) - He builds HTML out of wood.
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) Calculates changes relative to the previous DOM.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) - Picks up server-side HTML on the client.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) Changes the active route in the session.

### HTML and Export

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html) Forms a Storybook session shell for a given path.
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html) Lists the routes of static export.

## Limitations

- Service worker requires HTTPS or loopback. Statistical exports in advance includes known routes. For server parameters, run a built-in server Storybook or connect your application server.
