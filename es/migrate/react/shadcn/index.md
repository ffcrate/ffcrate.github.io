# shadcn/ui → FFCrate

Biblioteca · Cobertura parcial

129,902 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/shadcn-ui/ui)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `components.json, CSS variables, cva` | Tema, ColorRole, parámetros de componentes |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## Porta la función

Pase por el código fuente generado en su proyecto. Traiga las fichas de diseño a roles, variantes a la configuración Button/View. Dialog y Dropdown de sus componentes.

### Fuentes y fichas generadas

Leer los componentes originales dentro de la aplicación. Variantes computadas a través de cva, pasar atributos y sus propias funciones Rust.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compare las variantes visuales y los estados desactivados en ambos temas.

[Referencia del ejemplo](/es/libraries/theme/)

### Reemplazo manual de componentes

Recoger el mismo conjunto de nodos FFCrate y comprobar los controladores, y el registro de terceros ya no lee el nuevo código.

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

Compruebe la apertura, la interacción con el teclado y el cierre de la capa.

[Referencia del ejemplo](/es/components/bottom-sheet/)

## Comprueba el resultado

Compruebe el estado del teclado, el contraste de ambos temas y la tabla en una pequeña pantalla móvil.

## Qué admite FFCrate

El registro de paquetes y la importación automática de los componentes de la UI no son portátiles.

[Documentación de FFCrate](/es/libraries/theme/) · [Fuente primaria](https://ui.shadcn.com/docs)
