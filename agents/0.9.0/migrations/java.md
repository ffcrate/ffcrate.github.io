# Java / JVM → FFCrate

Replace one Swing view while keeping its model and work off the event dispatch thread.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | WindowSpec, Scene, window commands |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table, stable recording |
| `JDBC, Hibernate, Bean Validation` | Service port, ffcrate-db, verifiable types |
| `SwingWorker, Task<V>, Executor` | Worklet, Messages and Cancellation |

## Port the feature

Move one screen to the same input data.

### Windows, panels and streams

Translate the window and nested panels separately. Don't transfer EDT or FX Application Thread calls to Rust computing.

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

**Check your changes**

Open the second window and check the routing of actions by window ID.

[Example reference](/libraries/desktop/)

### Listeners, JavaBeans and Properties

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

**Check your changes**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Table models and selection

Move column types and sort to markup. Store the choice by the record ID, as the string index changes when filtered.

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

**Check your changes**

Sort and filter the table, then execute a command over the selected order.

[Example reference](/libraries/table/)

### JVM Code, SQL and Validation

Save the JVM service for the contract where it serves other applications. Transfer local transaction requests to the first Rust adapter.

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

**Check your changes**

Check the transaction failure, repeat, and string with quotes as a parameter.

### Long-term operations

Transmit messages to the task key. Update the tree in the UI stream through the progress event.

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

**Check your changes**

Run the operation and make sure the UI remains available, then cancel.

[Example reference](/libraries/hooks/#api)

23,605 GitHub · OpenJDK stars at 2026-12-04. [Source of indicator](https://github.com/openjdk/jdk)

## Comparison with FFCrate

### Layout and events

#### `Java / JVM`

Swing assembles the panels with layout managers, and actions and updates are tied to the AWT Event Manager.

[Project documentation](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

FFCrate allows you to explicitly simulate actions through Scene::update and assemble a layout from shared Rust nodes. The screen can be checked in Testkit without running a JVM.

[FFCrate documentation](/libraries/core/)

### Window and web pilot

#### `Java / JVM`

JavaFX groupes changes into scene graph and creates independent Stage windows.

[Project documentation](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate uses a single input, window management and UI model. The table screen can be piloted on the Web with the previous JVM server and separately opened natively.

[FFCrate documentation](/libraries/desktop/)

## Record the original behavior

Separate UI classes from DAOs, background tasks, and business rules. Mark EDT/JavaFX Application Thread, JNI, table-specific models, and DAO transactions.

## Port the view

Leave Spring or JVM services behind the old API. For UI, replace panels and listeners with Scene/Node, TableModel with strings with stable identifiers and ffcrate-table.

## Data and host

Move JDBC, sorting and files through an explicit contract. For Android, leave Intent consumption to Activity. For a Swing pilot on Linux, use a browser host or save the current native container.

## Compare both versions

Compare string exporting, localization sorting, imitating a long DAO, and completing an application in an unsupported environment.

[Project documentation](https://docs.oracle.com/javase/tutorial/uiswing/)

## Libraries and tools

- [JUnit](/migrate/java/junit/index.md)
- [Hibernate ORM](/migrate/java/hibernate/index.md)
- [JavaFX / OpenJFX](/migrate/java/javafx/index.md)
- [Jackson](/migrate/java/jackson/index.md)
- [JDBC](/migrate/java/jdbc/index.md)
- [Room](/migrate/java/room/index.md)
- [Swing / AWT](/migrate/java/swing/index.md)
- [WorkManager](/migrate/java/workmanager/index.md)
