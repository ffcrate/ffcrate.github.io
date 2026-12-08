# TanStack Table → FFCrate

Biblioteca · Cobertura parcial

28,706 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/TanStack/table)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table , estado de diagrama y filtro |
| `getRowId, rowSelection, pagination` | escribir clave, proyección de línea y VirtualRows |

## Porta la función

Eliminar las definiciones de columna, identificación de filas, filtros, clasificación y paginación del modelo de fila sin cabeza. Presentar líneas tipográficas a la ffcrate-table y hacer el filtro de estado parte de la ruta/modelo.

### Columnas, modelo de hilera y filtros

Both schemas expose an Order column and a Title column, use the order ID as the row key and derive display cells before drawing.

**Исходная интеграция**

```tsx
const table = useReactTable({
  data: orders,
  columns: [{ accessorKey: "id", header: "Order" }, { accessorKey: "title", header: "Title" }],
  getRowId: order => String(order.id),
  getCoreRowModel: getCoreRowModel(),
});
```

**API FFCrate для переноса**

`order_columns.rs`

```rust
const COLUMNS: [&str; 2] = ["Order", "Title"];

fn order_cells(id: u64, title: &str) -> (u64, [String; 2]) {
    (id, [id.to_string(), title.to_owned()])
}
```

**Verifica los cambios**

Give two orders the same title. Confirm that their row keys remain distinct.

### Estado controlado, selección y virtualización

Determinar si el servidor o la interfaz de usuario clasifica y filtra. Almacene la opción por clave, no el índice de la página actual.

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

Cambiar la página y volver a la entrada seleccionada.

[Referencia del ejemplo](/es/components/virtual-rows/)

## Comprueba el resultado

Compruebe la clasificación después del filtro, cambio de página, columnas computables, y el enfoque de la cadena editada.

## Qué admite FFCrate

El ffcrate-table tiene filtros y columnas. Los árboles de línea, agrupación y pinning de columna dependen de la implementación de la pantalla.

[Documentación de FFCrate](/es/libraries/table/) · [Fuente primaria](https://tanstack.com/table/latest)
