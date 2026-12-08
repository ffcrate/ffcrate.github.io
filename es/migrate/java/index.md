# Java / JVM → FFCrate

Sustituye una vista Swing, conserva su modelo y mantén el trabajo pesado fuera del hilo de eventos.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | Ventanas, Escena, comandos de ventana |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table , grabación estable |
| `JDBC, Hibernate, Bean Validation` | Puerto de servicio, ffcrate-db , tipos verificables |
| `SwingWorker, Task<V>, Executor` | Worklet, Mensajes y Cancelación |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Windows , paneles y arroyos

Traducir la ventana y los paneles anidados por separado. No transferir EDT o FX Application Thread llamadas a la computación Rust.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Verifica los cambios**

Abra la segunda ventana y compruebe el enrutamiento de acciones por ventana ID.

[Referencia del ejemplo](/es/libraries/desktop/)

### Escuchadores, JavaBeans y Propiedades

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```java
import javax.swing.*;

final class Counter extends JPanel {
    private int count;

    Counter() {
        setLayout(new BoxLayout(this, BoxLayout.Y_AXIS));
        var status = new JLabel("Count 0");
        var increment = new JButton("Add");
        var reset = new JButton("Reset");
        increment.addActionListener(event -> status.setText("Count " + ++count));
        reset.addActionListener(event -> {
            count = 0;
            status.setText("Count 0");
        });
        add(status);
        add(increment);
        add(reset);
    }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**Verifica los cambios**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Modelos de mesa y selección

Mover tipos de columnas y ordenar el marcado. Guardar la elección por el ID de registro, ya que el índice de cadena cambia cuando se filtra.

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

Ordenar y filtrar la tabla, luego ejecutar un comando sobre el pedido seleccionado.

[Referencia del ejemplo](/es/libraries/table/)

### Código JVM, SQL y Validación

Guardar el servicio JVM para el contrato donde sirve otras aplicaciones. Transferir solicitudes de transacción locales al primer adaptador Rust.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**Verifica los cambios**

Compruebe el fallo de transacción, repetir y cadena con citas como parámetro.

### Operaciones a largo plazo

Transmitir mensajes a la clave de tarea. Actualizar el árbol en la corriente UI a través del evento de progreso.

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

Ejecute la operación y asegúrate de que la interfaz de usuario esté disponible y luego cancele.

[Referencia del ejemplo](/es/libraries/hooks/#api)

23,605 GitHub · estrellas OpenJDK a 2026-12-04. [Fuente del indicador](https://github.com/openjdk/jdk)

## Comparación con FFCrate

### Diseño y eventos

#### `Java / JVM`

Swing monta los paneles con los administradores de diseño, y acciones y actualizaciones están vinculadas al AWT Event Manager.

[Documentación del proyecto](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

FFCrate permite simular explícitamente acciones a través de Scene::update y montar un diseño de los nodos Rust compartidos. La pantalla se puede comprobar en Testkit sin ejecutar un JVM.

[Documentación de FFCrate](/es/libraries/core/)

### Piloto de ventana y web

#### `Java / JVM`

Los grupos JavaFX cambian en el gráfico de escena y crean ventanas independientes de Etapa.

[Documentación del proyecto](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate utiliza un solo entrada, gestión de ventanas y modelo UI. La pantalla de la tabla se puede pilotar en la Web con el servidor JVM anterior y se abre por separado de forma nativa.

[Documentación de FFCrate](/es/libraries/desktop/)

## Anota el comportamiento original

Clases separadas de la UI de DAOs, tareas de fondo y reglas de negocio. Mark EDT/JavaFX Application Thread, JNI, modelos de mesa y transacciones DAO.

## Porta la vista

Deje los servicios de Primavera o JVM detrás de la antigua API. Para UI, sustitúyase los paneles y oyentes por Escena/Nodo, TableModel con cadenas con identificadores estables y ffcrate-table.

## Datos y anfitrión

Mover JDBC, clasificar y archivos a través de un contrato explícito. Para Android, deje el consumo de Intención a la Actividad. Para un piloto de Swing en Linux, utilice un host del navegador o guarde el contenedor nativo actual.

## Compara las dos versiones

Compare la exportación de cadenas, la clasificación de localización, imitando un DAO largo y completando una aplicación en un entorno sin soporte.

[Documentación del proyecto](https://docs.oracle.com/javase/tutorial/uiswing/)

## Bibliotecas y herramientas

- [JUnit](/es/migrate/java/junit/index.md)
- [ORM de Hibernate](/es/migrate/java/hibernate/index.md)
- [JavaFX / OpenJFX](/es/migrate/java/javafx/index.md)
- [Jackson](/es/migrate/java/jackson/index.md)
- [JDBC](/es/migrate/java/jdbc/index.md)
- [13 horas reunión privada Sala 5](/es/migrate/java/room/index.md)
- [Swing / AWT](/es/migrate/java/swing/index.md)
- [WorkManager](/es/migrate/java/workmanager/index.md)
