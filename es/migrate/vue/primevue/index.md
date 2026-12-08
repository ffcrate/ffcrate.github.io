# PrimeVue → FFCrate

Biblioteca · Cobertura parcial

14,448 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/primefaces/primevue)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `InputText, Select, usePrimeVue` | `Field, Select, ColorRole` |
| `DataTable, Dialog, Menu` | `ffcrate-table, Dialog, ContextMenu` |

## Porta la función

DataTable se divide en un conjunto de columnas, manipuladores de filtros, y un modelo de elección con IDs estables.

### Campos, opciones de selección y tema

Valor de transferencia, opciones de etiqueta y valor vacío. La plantilla de elementos es su propia función, el estado deshabilitado y el estado de foco son sus propiedades.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**Verifica los cambios**

Seleccione la opción desde el teclado y verifique la visibilidad del texto largo.

[Referencia del ejemplo](/es/components/select/)

### Cuadro y superposición

Mueva el modelo de clasificación, el filtro y las acciones de cadena, y defina las reglas de capa separadamente de los datos.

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

Ordenar la tabla y abrir el menú de la entrada seleccionada.

[Referencia del ejemplo](/es/libraries/table/)

## Comprueba el resultado

Compruebe el teclado popup, filtro multivalor, selección de líneas después de la clasificación, y el diseño móvil.

## Qué admite FFCrate

Para DataTable complejo, compruebe por separado el árbol de cuerdas, cargando páginas del servidor y vinculando campos de formularios.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://primevue.dev/)
