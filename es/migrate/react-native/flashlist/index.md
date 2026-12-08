# FlashList → FFCrate

Biblioteca · Se puede mover

7,260 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/Shopify/flash-list)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | FlashList:::nuevas y claves de los datos |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | VirtualRows, medición y restauración del ancla |

## Porta la función

Mover IDs de elementos, tipos de cadenas y tamaño estimado. Comience con FlashList, compruebe VirtualRows si necesita una altura variable, y mantenga el modelo de edición a la tecla de cadena.

### Datos, clave y tipo de línea

Guardar el ID y la forma en que midas las filas, mantener los estados visuales en registro. Establecer los diferentes tipos de artículos como una función separada.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Verifica los cambios**

Scroll a través de las grabaciones mixtas, luego reorganizar el contenido.

[Referencia del ejemplo](/es/components/flash-list/)

### Altura de la lista y ancla

Si las alturas son diferentes, compare la versión medida. Los insertos en la parte superior se procesan utilizando la clave del registro visible y el offset.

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

Insertar el registro por encima de la actual, comparar el desplazamiento antes y después.

[Referencia del ejemplo](/es/components/virtual-rows/)

## Comprueba el resultado

Medir la lista larga y la tasa de llenado después de una rápida aventura, ahorre la posición al insertar / eliminar la línea de la parte superior.

## Qué admite FFCrate

Ranuras y algoritmo de procesamiento de elementos de reacción FlashList no son portátiles.

[Documentación de FFCrate](/es/components/flash-list/) · [Fuente primaria](https://shopify.github.io/flash-list/)
