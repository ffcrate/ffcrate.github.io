# Table

Muestra registros en columnas tipadas con ordenación, selección y filtro por fechas.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/table/) · [Ejemplo incorporado](/playground/embed/components/table/)

Las bibliotecas utilizadas son ffcrate-table.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_table::{Column, Table};

#[component]
fn example(cx: &mut Scope<'_>, columns: &[Column<(u64, String)>], rows: &[(u64, String)]) -> Node {
    let key = cx.action("results");
    view! { <Table key={key} label="Activity" columns={columns} rows={rows} row_id={|row| row.0}/> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Sort, Table};

#[component]
fn table(cx: &mut Scope<'_>) -> Node {
    let sorting = knob(cx, "table", "sort").to_owned();
    let count = knob(cx, "table", "rows").parse::<u64>().unwrap_or(6);
    let ascending = use_state(|| true);
    let observed = use_state(String::new);
    let direction = if *observed.get() == sorting {
        *ascending.get()
    } else {
        sorting != "desc"
    };
    let reorder = on_press(|e| {
        observed.set(e, sorting.clone());
        ascending.set(e, !direction);
    });
    let data: Vec<_> = (1..=count)
        .map(|id| (id, (720 + id * 233 % 524) as i32))
        .collect();
    let columns = [
        Column::new(
            "project",
            "Project",
            Track::Pixels(76.0),
            |row: &(u64, i32)| {
                view! { <Text text={format!("№{}", row.0)}/> }
            },
        ),
        Column::new("run", "Completed", Track::Fr(1.0), |row: &(u64, i32)| {
            view! { <Text text={row.1.to_string()}/> }
        })
        .sortable(reorder, |a, b| a.1.cmp(&b.1)),
    ];
    let sort = Sort {
        column: "run",
        ascending: direction,
    };
    view! {
        <Table key={15} label="Projects" columns={&columns} rows={&data}
               row_id={|row| row.0} height={130.0} sort={Some(sort)}/>
    }
}
```

## Métodos

- `new` ( `key, name, &[Column<T>], &[T], fn(&T) → u64` ) — Utiliza datos e identificadores pertenecientes a la escena.
- `sort` ( `Option<Sort>` ) — Columna activa y dirección de clasificación.
- `period` ( `(DateRange, fn(&T) → Date)` ) — Deja las líneas que caen dentro del período.
- `selection` ( `(u64, &BTreeSet<u64>)` ) — comunica el ID de la línea seleccionada a través de ItemPress.
- `height` ( `f32` ) — Altura de la parte desplazable de la tabla.

### Columnas y Sortición

`Column::new` conecta el título, la línea de ancho y la función que construye una célula de `&T`. Publica el comparador a través de `sortable` y almacena un nuevo valor `Sort` en `Scene::update`.

### Periodo y elección de líneas

La filtración se ajusta con el rango de fecha incluyente. actualizar `DateRange` después de comprobar los campos, transferir a `period` la función de obtener una fecha de la línea y extraer `matching_rows` junto al filtro. Almacenar las ID seleccionadas separadamente de la orden que se muestra.

### Verifique el ejemplo

Establecer el rango de fechas, ordenar una columna y seleccionar una fila. Cambiar el orden de la clase y comprobar que el mismo registro se mantiene seleccionado.

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
