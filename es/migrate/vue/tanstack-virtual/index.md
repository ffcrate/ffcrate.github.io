# TanStack Virtual → FFCrate

Biblioteca · Cobertura parcial

7,226 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/TanStack/virtual)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | VirtualRows, tamaño de línea y mirador |
| `scrollToIndex, getItemKey, scrollOffset` | FlashList, llave y offset |

## Porta la función

Mover las teclas de cadena estables, overscan y posición de anclaje. Use VirtualRows para la misma altura, comience con FlashList para los listados simples.

### Ventana virtual y medición

Ahorre la estimación de sobrescosto y tamaño donde afectan a UX. Para la altura variable, confirme las mediciones después de cambiar el tamaño de la ventana.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Verifica los cambios**

Compare la lista de desplazamiento rápido de alturas variables.

[Referencia del ejemplo](/es/components/virtual-rows/)

### Ancla y software de desplazamiento

Enlazar el índice a la muestra actual. Cuando se inserta en la parte superior, restaurar la posición en el ID y sesgo relativo.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Verifica los cambios**

Filtrar la mitad de la lista, volver al registro anterior.

[Referencia del ejemplo](/es/components/flash-list/)

## Comprueba el resultado

Insertar las líneas por encima del área visible y medir el salto de desplazamiento. Repita con varias alturas de fila.

## Qué admite FFCrate

Si el virtualizador original mide elementos arbitrarios, transfiera las reglas de medición y compense por separado.

[Documentación de FFCrate](/es/libraries/layout/) · [Fuente primaria](https://tanstack.com/virtual/latest)
