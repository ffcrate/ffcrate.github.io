# Web-Host

Rendere semantisches HTML, verarbeite Eingaben in einer Rust/Wasm-Sitzung und biete öffentliche Routen offline an.

Plattformen — Web.

Rust rendert das anfängliche HTML und berechnet aus späteren Aktionen DOM-Änderungen. Bei der Hydration übernimmt der Browser das vorhandene DOM mit den passenden Knotenschlüsseln.

Der statische Export enthält Routen-HTML, Wasm, App-Manifest und Service Worker. Im Web Storybook kannst du einen laufenden Export öffnen.

## Schnellstart

Rust wasm32-unknown-unknown · aus der Wurzeln der Rezeptor

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Öffnen Sie /counter/ auf localhost:4387. Die Seite gibt HTML und verbindet Rust/Wasm für die Verarbeitung von Drücken.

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

## Verwendung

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

### Render und Patch

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) - Er baut HTML aus Holz.
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) Berechnet Änderungen gegenüber dem vorherigen DOM.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) - Nimmt serverseitiges HTML auf dem Client auf.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) Ändert die aktive Route in der Sitzung.

### HTML und Export

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html) Bildet eine Storybook-Session-Shell für einen bestimmten Pfad.
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html) Listen die Routen des statischen Exports.

## Beschränkungen

- Service worker erfordert HTTPS oder loopback. Statische Export enthält vorherige Routen. Für Serverparameter starten Sie einen eingebauten Server Storybook oder verbinden Sie den Server Ihrer Anwendung.
