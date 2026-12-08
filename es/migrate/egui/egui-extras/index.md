# egui_extras → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `TableBuilder, Column::auto, striped` | ffcrate-table , RowId, diagrama de columna |
| `install_image_loaders, RetainedImage` | ffcrate-assets , imagen y límites |

## Porta la función

Mover TableBuilder y columnas a ffcrate-table. Establecer tamaños de columna, teclas de línea estable, clasificación y políticas de selección de datos.

### Columnas y barras de línea

Compare los anchos y el orden de los altavoces. Guarde la opción por ID y compruebe la protección de permutación visual.

`table.rs`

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

**Verifica los cambios**

Cambiar el ancho de la ventana y ordenar la tabla.

[Referencia del ejemplo](/es/libraries/table/)

### Descargadores y renderización de recursos

Descargue el Asset eliminar del marco, transfiera el recurso terminado o el retroceso.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**Verifica los cambios**

Abre la pantalla con una imagen local y una remota faltante.

[Referencia del ejemplo](/es/components/image/)

## Comprueba el resultado

Revise el pergamino de la tabla larga, ahorre selección, teclado y estado de mesa vacío.

## Qué admite FFCrate

SVG local, TIFF y cargadores de imagen arbitrarios verifican las capacidades del host.

[Documentación de FFCrate](/es/libraries/table/) · [Fuente primaria](https://docs.rs/egui_extras/latest/egui_extras/)
