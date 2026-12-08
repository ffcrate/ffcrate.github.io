# Fast Refresh

Recarga una escena Rust compatible en desarrollo mientras el entorno nativo mantiene su estado.

Plataformas — macOS · Windows .

El entorno de desarrollo vigila el paquete de la escena y lo recompila de forma incremental. Carga el nuevo módulo al comprobar su ABI.

Mantén compatibles las claves y los tipos de estado al editar vistas o controladores. Si cambia el entorno o la ABI de la escena, recompila el entorno.

## Inicio rápido

macOS o Windows · perfil de debug

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En el host nativo, deja el texto en el campo y luego cambia la firma en apps/storybook/scene. La siguiente colección de trabajo sustituirá la escena.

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

## Usage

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

### Host y conexión

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) registra los caminos a seguir durante el desarrollo.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) - Reemplaza la implementación de la escena con un montaje compatible listo.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) - Exporta el punto de entrada del módulo de reemplazo.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) - Da al anfitrión la oportunidad de aceptar una actualización de escena.

## Limitaciones

- Después de cambiar el ABI, los tipos de host o los recursos nativos del host deben ser reabsorbidos. Los efectos locales se descargan y se registran de nuevo después de que la escena sea reemplazada con éxito.
