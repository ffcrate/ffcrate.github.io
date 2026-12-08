# Controles

Crea formularios con campos etiquetados, botones, interruptores y listas de selección con búsqueda.

Plataformas — macOS · Windows · Web.

`Field` coloca etiqueta, ayuda y aviso de validación junto al campo. Guarda el valor en el modelo o en el estado del componente.

Usa `Select` para elegir una o varias opciones con búsqueda. Puedes diseñar el botón de apertura y cada fila de opciones.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Abre Controls, cambie el valor del campo y haga clic en Avance. Select muestra la búsqueda y la selección múltiple.

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### Botones y estados

- [`Button`](/api/rust/ffcrate/struct.Button.html) Tamaño, variante, disponibilidad, zona de carga y de tacto.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) Un grupo de botones con acciones independientes.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) Escala Medible o indicador de expectativa.

### El campo y la elección

- [`Field`](/api/rust/ffcrate/struct.Field.html) Campo con firma, pista, tipo de entrada y error.
- [`Select`](/api/rust/ffcrate/struct.Select.html) Selección individual o múltiple, búsqueda y diseño propio.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) Seleccione, solicite y abra el menú.
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) Una bandera con estado normal y mixto.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) elección Mutually exclusiva con la navegación del teclado.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) - Interruptor de doble posición.

## Limitaciones

- Descripción del error Field muestra el estado que la aplicación especifica. El control y las reglas de almacenamiento se cumplen con su escenario.
