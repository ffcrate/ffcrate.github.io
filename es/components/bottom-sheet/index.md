# Bottom Sheet

Abre un panel inferior con posiciones de encaje, contenido desplazable y manejo del teclado.

Plataformas - macOS , Windows , iOS , Android y la web.

[Controles Storybook](/playground/components/bottom-sheet/) · [Ejemplo incorporado](/playground/embed/components/bottom-sheet/)

Las bibliotecas utilizadas son ffcrate-bottom-sheet.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## Ejemplo

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

## Métodos

- `new` ( `(GlobalId, u64, &str, &[Detent])` ) — identificador de panel, rango de acciones, nombre y posición disponibles.
- `render` ( `(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)` ) — recoge un panel con un sombrero, una lista y un sótano.
- `update` ( `(&mut State, &Action, Size, Edges)` ) — Procesa arrastrar y soltar y devuelve el evento tipo.
- `mode` ( `Mode` ) — Modal o capa permanentemente disponible.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape` ( `bool` ) — Configures the reasons for closure independently.
- `sequential` ( `bool` ) — Limita el giro a una posición vecina.

### Posiciones del Grupo

Establecer Detent::Points o Detent::Fraction en orden ascendente. El Estado almacena el índice. Seleccione una posición a través de snap_to o arrastre la pluma.

### Teclado y desplazamiento

El panel se eleva por encima del teclado, y el contenido se desplaza entre la tapa fija y el sótano, y después de ocultar el teclado, el panel vuelve a la posición seleccionada.

### Régimen y acontecimientos Modales

Mode::Modal mantiene el foco dentro del panel. Mode::Persistent le permite interactuar con la pantalla. Change::Dismissed informa que ha cerrado el panel.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
