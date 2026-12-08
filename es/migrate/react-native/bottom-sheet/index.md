# Gorhom Bottom Sheet → FFCrate

Biblioteca · Cobertura parcial

9,113 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/gorhom/react-native-bottom-sheet)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | BottomSheet, Capa, Medición de contenidos |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## Porta la función

Mover puntos de snap, fondo modal y contenedor de desplazamiento a ffcrate-bottom-sheet o Dialog para un script simple. explícitamente conjunto arrastrar la propiedad y el comportamiento del teclado.

### Capa incorporada y puntos de snap

Describir las posiciones permitidas, el tamaño máximo y la colocación para el área segura. Guardar la apertura en el modelo de pantalla de inicio.

`bottom_sheet.rs`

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

**Verifica los cambios**

Echa un vistazo a contenido corto y largo en ambas orientaciones.

[Referencia del ejemplo](/es/components/bottom-sheet/)

### Teclado y desplazamiento anidado

Determine la prioridad de la hoja de desplazamiento vertical y arrastrar y un propietario de la elevación del teclado.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Verifica los cambios**

Poco a poco tire de la lista y luego mueva el panel con el teclado abierto.

## Comprueba el resultado

Revise el cableado, deprisa después del movimiento rápido, el tamaño del teclado, desmontar y volver a iOS y Android .

## Qué admite FFCrate

Interacciones complejas con gestos anidados y puntos de snap no estándar verifican por separado.

[Documentación de FFCrate](/es/api/#ffcrate-bottom-sheet) · [Fuente primaria](https://gorhom.dev/react-native-bottom-sheet/)
