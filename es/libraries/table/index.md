# Tablas

Define columnas con tipos de Rust, ordena registros, selecciona filas y filtra por un intervalo de fechas inclusivo.

Plataformas — macOS · Windows · Web.

Define ancho y renderizado de celda en `Column<T>`. Añade un comparador para ordenar por esa columna. `DateRange` incluye ambas fechas límite.

Guarda el orden y los identificadores seleccionados en el modelo. La tabla mantiene la cabecera visible y monta un intervalo de filas.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Establecer un rango de fecha y ordenar una columna en la tabla de actividad. La cuenta de fila sigue el filtro.

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Button key={filter} action={filter} label={caption}/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

## Rust API

### Tablas y tablas

- [`Column`](/api/rust/ffcrate_table/struct.Column.html) Describe la celda, la anchura y, si es necesario, la comparación.
- [`Table::period`](/api/rust/ffcrate_table/struct.Table.html#method.period) Excluye líneas fuera del calendario.
- [`Table::selection`](/api/rust/ffcrate_table/struct.Table.html#method.selection) - Conecta la elección en el conjunto de ID guardado.
- [`Sort::toggle`](/api/rust/ffcrate_table/struct.Sort.html#method.toggle) Intercambia la dirección de la columna seleccionada.

### Valores de calendario

- [`Date`](/api/rust/ffcrate_table/struct.Date.html) Fecha del calendario con comprobación de admisibilidad.
- [`DateRange::parse`](/api/rust/ffcrate_table/struct.DateRange.html#method.parse) - Lee dos fronteras en el formato de GYGG-MM-DD.
- [`RangeError`](/api/rust/ffcrate_table/enum.RangeError.html) - Errores de perspicacia y orden de fronteras.

## Limitaciones

- La clasificación y los ID seleccionados se almacenan por la aplicación. Cuando se filtra, seleccione si tiene que guardar la selección de líneas ocultas.
