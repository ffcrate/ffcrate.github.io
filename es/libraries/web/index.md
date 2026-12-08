# Host web

Renderiza HTML semántico, maneja las entradas en una sesión Rust/Wasm y sirve rutas públicas sin conexión.

Plataformas — Web.

Rust genera el HTML inicial y calcula cambios del DOM a partir de las acciones siguientes. Al hidratar, el navegador conecta el DOM existente y conserva las claves de nodo que coinciden.

La exportación estática incluye HTML de rutas, Wasm, el manifiesto de la aplicación y un service worker. Abre el Storybook web para probarla.

## Inicio rápido

Rust wasm32-unknown-unknown · de la raíz repositorio

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Abre /counter/ en localhost:4387.La página da HTML y se conecta Rust/Wasm para procesar las presiones.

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

### Render y Patchi

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) - Construye HTML fuera de madera.
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) Calcula cambios relativos al DOM anterior.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) - Recoge HTML del lado del servidor en el cliente.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) Cambia la ruta activa en la sesión.

### HTML y exportación

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html)Forma una cáscara de sesión Storybook para un camino dado.
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html) enumera las rutas de exportación estática.

## Limitaciones

- El operador de servicio requiere HTTPS o loopback. La exportación estática incluye rutas conocidas previamente. Para los parámetros del servidor, lanzar un servidor integrado Storybook o conectar el servidor de su aplicación.
