# Macros de marcado

Escribe un árbol JSX en Rust. Comprueba las clases de utilidad y las rutas al compilar.

Plataformas — macOS · Windows · Web.

`view!` expande etiquetas y propiedades de JSX a llamadas de Rust. Entre llaves se usan expresiones Rust.

`classes!` comprueba los nombres de las clases al compilar. `#[component]` nombra los espacios de hooks a partir de sus variables. `file_routes!` construye una tabla de rutas desde archivos.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate --example counter
```

El ejemplo de examples/counter.rs recoge una etiqueta JSX y muestra el estado en vivo.

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## Usage

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### Marca y estilo

- [`view!`](/api/rust/ffcrate/macro.view.html) recoge contenedores, controles incorporados y capas de etiquetas JSX tipo.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) - Revisa las utilidades y devuelve un conjunto de reglas.

### Componentes y rutas

- [`component`](/api/rust/ffcrate_macros/attr.component.html) – Enlaces ganchos a nombres de ranura y registra el nombre para DevTools .
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) Crea una tabla de ruta de los archivos en la etapa de montaje.

## Limitaciones

- La dependencia de los macros viene a través del ffcrate. Las propiedades y las clases se verifican al compilar el origen.
