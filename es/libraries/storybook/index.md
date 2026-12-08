# Storybook

Prueba escenas compartidas en entornos nativos y web, ajusta sus controles y ejecuta ejemplos JSX.

Plataformas — macOS · Windows · Web.

`ffcrate-gallery-scene` contiene las historias compartidas. `ffcrate-gallery` las abre en escritorio y `ffcrate-web-storybook` las exporta a HTML y Wasm.

El entorno nativo de depuración puede recargar el módulo de escena desde `ffcrate-gallery-live-scene`. La documentación incrusta las historias del navegador.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Elige un componente, una biblioteca, una pantalla o un escenario en la barra lateral. Las historias compartidas aparecen en el navegador y en el catálogo nativo.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Button key={switch} action={switch} label={label}/>
            <View class="gap-2">{rows}</View>
        </View>
    }
}
```

## Rust API

### Catálogo

- [`Story`](/api/rust/ffcrate_gallery_scene/catalog/struct.Story.html) Nombre, descripción, función de construcción de plataformas y etapas.
- Modelo [`StoryView`](/api/rust/ffcrate_gallery_scene/catalog/struct.StoryView.html), configuración de página y host actual.
- [`Availability`](/api/rust/ffcrate_gallery_scene/catalog/enum.Availability.html) Historia general, nativa o del navegador.
- [`catalog::listed`](/api/rust/ffcrate_gallery_scene/catalog/fn.listed.html) Historias disponibles en el host.

### Los anfitriones

- [`Gallery`](/api/rust/ffcrate_gallery_scene/struct.Gallery.html) - Escena y manipuladores del catálogo nativo.
- [`Storybook`](/api/rust/ffcrate_web_storybook/struct.Storybook.html) - Escena del catálogo del navegador.

## Limitaciones

- Los perfiles del navegador reproducen las dimensiones y las áreas seguras del dispositivo. Comprueba las funciones del sistema en el entorno nativo de la plataforma de destino.
