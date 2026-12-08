# Qt / QML → FFCrate

Anota el modelo, la ordenación y la selección de una vista Qt antes de rehacerla en JSX.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Item, property, signal, Connections` | Nodo, Estado y Acción |
| `anchors, RowLayout, ColumnLayout` | Vista, flex, rejilla y limitaciones |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table, cadenas de identificación, registros visibles |
| `QThread, queued signal, Job` | Mensajes de trabajo, host y tipo |
| `Qt Multimedia, QWindow, platform plugin` | Paquetes de sistema, Ventanas, Capacidades de acogida |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Árbol QML, Propiedades y señales

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```qml
import QtQuick
import QtQuick.Layouts

RowLayout {
    required property string title
    required property bool urgent
    Text { text: parent.title }
    Text { visible: parent.urgent; text: "Urgent" }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Toggle the flag and keep the enclosing row identity unchanged.

### Anclas, diseños y presentaciones

Anclajes de posición separados de anclas, tamaños e indentaciones de tracción cruzada, reensamblan anclas complejas en grupos.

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

Redimensione la ventana y active el escalado.

[Referencia del ejemplo](/es/libraries/layout/)

### Mesas modelo y delegados

Diluya los datos de cadena, la vista celular y la notificación de cambio. Envíe la clasificación y el filtro a la parte de prueba.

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

Actualizar un proveedor sin perder la cadena activa y el filtro.

[Referencia del ejemplo](/es/libraries/table/)

### Corrientes y conexión desconexa

El código computacional toma los datos que lo poseen. Tenga en cuenta qué objetos permanecen en el flujo GUI, y cuando el productor termina.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

Confirme la posibilidad de cancelar y cerrar la ventana durante el procesamiento.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Módulos de sistema, ventanas y sistema operativo objetivo

Hacer una matriz de sistemas operativos y operaciones de destino. Primero, comprobar hosts reales para renderizado, teclado y multimedia.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Ejecute una escena en cada host, incluyendo características no disponibles.

3,134 estrellas GitHub · Base Qt al 2026-12-04. [Fuente del indicador](https://github.com/qt/qtbase)

## Comparación con FFCrate

### Diseño y modelo

#### `Qt / QML`

Qt Quick links QML bindings y modelos C++/QObject. Qt Widgets utiliza sus controles y modelos.

[Documentación del proyecto](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

En FFCrate , los nodos Rust y Action vinculan la vista al modelo de tipo directamente, y Scene puede ser publicado en el host nativo y en el DOM semántico.

[Documentación de FFCrate](/es/libraries/core/)

### Cuadro e informe

#### `Qt / QML`

Qt Modelo/View Enlaces modelo, representación y delegados celulares.

[Documentación del proyecto](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

La tabla FFCrate acepta columnas tipo y teclas de cuerda estables, y el período, filtro y selección puede ser verificada por escenarios individuales en una escena compartida.

[Documentación de FFCrate](/es/libraries/table/)

## Anota el comportamiento original

Inventario QObject life, QAbstractItemModel, QML bindings, Qt Quick Scene Graph y C+ módulos. Especifique dónde se requiere Linux/embedded.

## Porta la vista

Sustitúyase QML Artículos y QWidget con View/Node. Las señales/slots concuerdan con Action and Snapshots, Visual States to Styles and Transition. Deje un host existente con una superficie dedicada durante la fase de transición.

## Datos y anfitrión

Guardar configuración y esquema SQLite. Para las bibliotecas C++, utilice su propio límite angosto ABI C en la aplicación receptora y los mensajes escritos.

## Compara las dos versiones

Compare la clasificación y los delegados, hotkeys, sistema IME, lector de pantalla y plataforma de ejecución antes de eliminar el host anterior.

[Documentación del proyecto](https://doc.qt.io/qt-6/qtqml-index.html)

## Bibliotecas y herramientas

- [GStreamer](/es/migrate/qt/gstreamer/index.md)
- [Qt Quick / QML](/es/migrate/qt/qt-quick/index.md)
- [Qt Multimedia](/es/migrate/qt/qt-multimedia/index.md)
- [Slint/imágenes incrustadas](/es/migrate/qt/embedded/index.md)
- [Gráficos Qt](/es/migrate/qt/qt-graphs/index.md)
- [Qt Modelo/View](/es/migrate/qt/qt-model-view/index.md)
- [Qt SQL](/es/migrate/qt/qt-sql/index.md)
- [Wayland / Linux](/es/migrate/qt/wayland/index.md)
