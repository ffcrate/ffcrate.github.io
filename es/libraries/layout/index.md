# Distribución y listas

Coloca los hijos con Flex o Grid. Usa desplazamiento y filas virtualizadas para listas largas.

Plataformas — macOS · Windows · Web.

Configura dirección, separación y alineación en `View`. Usa pistas fijas o proporcionales para la cuadrícula, o una pila para superponer hijos.

`FlashList` y `VirtualRows` montan un intervalo alrededor del área visible. Mantén una clave estable para el contenedor y usa el identificador de registro para cada fila.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Abre el layout y comparar las pistas fixas y flexibles. Las listas tienen un giro y una virtualización.

## JSX

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### Contenedores

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) - Localiza los nudos horizontalmente.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) - Localiza los nudos verticalmente.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) Crea una cuadrícula con pistas fijas y compartidas.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) - Establecer los elementos del niño en orden.

### El recorrido y las listas

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) Desplazando el árbol de la hija en un área limitada.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) Virtualiza las cadenas FlashItem.
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) Virtualiza sus propios nodos con una determinada altura de cadena.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html) Sostenga un panel largo en la parte visible de su contenedor.

### Tipos

- [`Track`](/api/rust/ffcrate/enum.Track.html) Especifica la pista en píxeles lógicos o fracciones de espacio libre.
- [`Align`](/api/rust/ffcrate/enum.Align.html) - Selecciona la alineación del eje transversal.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html) Almacena el ID, el texto y la firma adicional de la línea.

## Limitaciones

- Pon la clave al nodo girable y limitar su altura. Para las líneas virtuales propias, la altura seleccionada debe coincidir con su complejidad.
