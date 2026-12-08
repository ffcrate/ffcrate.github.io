# FlashList

Renderiza el tramo visible de una lista larga a partir de valores FlashItem con clave.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/flash-list/) · [Ejemplo incorporado](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## Ejemplo

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## Métodos

- `items` ( `Iterable<FlashItem>` ) — Registros en orden de visualización.
- `row_height / overscan` ( `f32 / usize` ) — Altura de fila igual y número de líneas de repuesto.
- `action` ( `u64` ) — ItemPress action for pressed entry.

### Los datos en lugar de la línea de madera

Transmitir cada registro `FlashItem` con un ID permanente, nombre y segunda línea. Para la prueba de rendimiento se puede crear una fuente numerada a través de `numbered`.

### Acción y productividad

Renderer desliza la ventana visible y varias líneas de rescate. Cuando presiona leer `Action::item`, para determinar el registro después de la clasificación o la filtración.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
