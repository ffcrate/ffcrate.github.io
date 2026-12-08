# Windows Community Toolkit → FFCrate

Biblioteca · Cobertura parcial

1.099 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/CommunityToolkit/Windows)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AdaptiveGridView, WrapPanel, StaggeredPanel` | Vista, cuadrícula, envoltura y mirador |
| `Behaviors, DataGrid, SettingsCard` | `Node, Action, ffcrate-table` |

## Porta la función

Identificar los diseños, comportamientos y las funciones de plataforma que utilizas, igualarlas con Nodo, acciones tipodas, y WindowCommand, manteniendo la aplicación nativa vinculante.

### AdaptiveGridView, WrapPanel y diseño

Mueva el ancho mínimo de la tarjeta y las reglas de transferencia. Revise el complejo diseño estancado con diferentes alturas de elementos.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Verifica los cambios**

Cuando la ventana se estrecha, las tarjetas se mueven a la siguiente línea.

[Referencia del ejemplo](/es/libraries/layout/)

### Comportamientos y Controles Avanzados

Las acciones de comportamiento se registran explícitamente en la escena.Esquema de tabla separada y selección del tema y cromo Windows.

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

Compare órdenes de clasificación y ejecución desde el teclado.

[Referencia del ejemplo](/es/libraries/table/)

## Comprueba el resultado

Compruebe Narrator, tamaños en diferentes DPIs y obtener comandos del sistema en múltiples ventanas.

## Qué admite FFCrate

Compruebe cada función de plataforma que utilice como parte de su host Windows.

[Documentación de FFCrate](/es/libraries/desktop/) · [Fuente primaria](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/windows/)
