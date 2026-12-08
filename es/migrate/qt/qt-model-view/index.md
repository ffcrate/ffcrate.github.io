# Qt Modelo/View → FFCrate

API y estándares · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `QAbstractItemModel, QModelIndex, delegate` | mesa, ID y editor de celdas |
| `QSortFilterProxyModel, dataChanged` | Una instantánea de líneas visibles y use_memo |

## Porta la función

Adjuntar el índice persistente del modelo a ID, rol a los campos DTO. Los delegados imaginan Nodo, filtrando y clasificando calculando cadenas derivadas.

### Modelos, delegados y edición

El acceso al registro se traduce de QModelIndex al modelo ID, formato - a la capa de columna.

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

Ordenar la tabla con selección activa.

[Referencia del ejemplo](/es/libraries/table/)

### Clasificación, filtración y cambio de datos

Enciende la versión de datos, ordenar y filtrar dependiendo. Después de actualizar la línea, recalcular la proyección correcta.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Verifica los cambios**

Cambia el valor por el cual la cadena está clasificada.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe las selecciones después de la reorden, menú contextual, inserción de la línea y edición filtrada.

## Qué admite FFCrate

ProxyModel y arrastrar entre modelos requieren sus propias reglas.

[Documentación de FFCrate](/es/libraries/table/) · [Fuente primaria](https://doc.qt.io/qt-6/model-view-programming.html)
