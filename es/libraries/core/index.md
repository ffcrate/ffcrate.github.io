# Núcleo de FFCrate

Construye una escena a partir del estado, maneja acciones y dibuja su árbol en un Canvas nativo o en el DOM.

Plataformas — macOS · Windows · Web.

`Scene::view` construye el árbol a partir del modelo. El entorno pasa la entrada a `Scene::update`, ejecuta sus comandos de ventana y dibuja el nuevo árbol.

Mantén las claves de los nodos para conservar foco, posición de desplazamiento y estado de edición. El núcleo admite `no_std` con `alloc`. Una placa necesita un entorno de entrada y dibujo.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate --example counter
```

En la ventana abierta, haga clic en Increment. El significado cambia en el escenario y el anfitrión muestra un nuevo árbol.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### La escena y el estado

- [`Scene`](/api/rust/ffcrate/trait.Scene.html) Construye un árbol, aplica acciones y recibe eventos de ciclo de vida.
- [`Model`](/api/rust/ffcrate/struct.Model.html) Almacena los valores y el estado de los componentes montados.
- [`View`](/api/rust/ffcrate/struct.View.html) Determina la ventana y la ruta para la que se construye el árbol.
- [`Action`](/api/rust/ffcrate/struct.Action.html) Proporciona tipo de evento, clave de destino, valor y coordenadas.

### Los huesos y los negros

- [`Node`](/api/rust/ffcrate/struct.Node.html) Nodo de texto, contenedor o elemento interactivo.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) Mide madera, procesa la entrada y dibuja a través de Canvas.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) Un contrato de dibujo que el anfitrión implementa.

## Limitaciones

- Para las claves, seleccione valores únicos dentro de la ventana. la clave y el identificador de acción tienen diferentes propósitos.
