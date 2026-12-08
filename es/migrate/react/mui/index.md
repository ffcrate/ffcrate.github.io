# Material UI → FFCrate

Biblioteca · Cobertura parcial

99,438 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/mui/material-ui)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Button, TextField, CircularProgress` | `Button, Field, Progress` |
| `createTheme, sx, palette` | Tema, ColorRole, clases |
| `MUI Dialog, Popover, Menu` | `Dialog, Popover, ContextMenu` |
| `MUI X DataGrid, getRowId, sortModel` | ffcrate-table , ID de línea, filtro |

## Porta la función

Transfiera las fichas temáticas a semántica ColorRole y clases. Match Button/TextField/Select/Dialog y resaltar DataGrid, DatePicker o ComboBox en contratos separados.

### Botón, TextField e Indicadores

Compare el tamaño, la variante, la etiqueta, las reglas de discapacidad y el error. Para entrar, guardar el borrador/valor y comprobar cuando usted envía.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Verifica los cambios**

Check ReadOnly, required, Error y Enfoque Asequible.

### ThemeProvider y opciones

Mueve las fichas y prioridades dominantes. sx con selectores de CSS expresan opciones de componentes.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Verifica los cambios**

Cambiar ambos temas, comprobar para discapacitados y de alto contraste.

[Referencia del ejemplo](/es/libraries/theme/)

### Dialog, Menú, Popover y Focus

Especifique explícitamente la transición causal del cierre y el enfoque de retorno. Confirme el orden de las capas en el menú anidado.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Verifica los cambios**

Abra el diálogo con el teclado, cierre el Escape y devuelva el foco.

[Referencia del ejemplo](/es/components/dialog/)

### Rejilla de datos y selección de líneas

Mueva el diagrama de altavoces, el modelo de tipo y el filtro a estado. Compruebe las células de edición y la virtualización en volumen real.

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

Aplicar el período y ordenar, a continuación, editar la línea seleccionada.

[Referencia del ejemplo](/es/libraries/table/)

## Comprueba el resultado

Verifique el discapacitado, el enfoque, los estados requeridos/error, la densidad y el formato localizado en ambos temas.

## Qué admite FFCrate

Los componentes están disponibles para fines, las variantes, el paquete MUI X, la virtualización y las interacciones anidadas se verifican por separado.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://mui.com/material-ui/getting-started/)
