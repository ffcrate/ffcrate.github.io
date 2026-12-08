# Qt / QML → FFCrate

Save the model, sorting and selection behavior of one Qt view before rebuilding it in JSX.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Item, property, signal, Connections` | Node, State and Action |
| `anchors, RowLayout, ColumnLayout` | View, flex, grid and limitations |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table, ID strings, visible records |
| `QThread, queued signal, Job` | Worklet, host and typed messages |
| `Qt Multimedia, QWindow, platform plugin` | System Packages, WindowSpec, Host Capabilities |

## Port the feature

Move one screen to the same input data.

### QML Tree, Properties and Signals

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

**Check your changes**

Toggle the flag and keep the enclosing row identity unchanged.

### Anchors, layouts and presentations

Separate position anchors from cross-stretch anchors, sizes and indentations, reassemble complex anchors into groups.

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

**Check your changes**

Resize the window and enable scaling.

[Example reference](/libraries/layout/)

### Model tables and delegates

Dilute the string data, the cell view, and the change notification. Send the sorting and filter to the test part.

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

Update one vendor without losing the active string and filter.

[Example reference](/libraries/table/)

### Streams and queued connection

The computational code takes the data that owns it. Note which objects stay on the GUI stream, and when the producer ends.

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

Confirm the possibility of canceling and closing the window during processing.

[Example reference](/libraries/hooks/#api)

### System modules, windows and target OS

Make a matrix of target operating systems and operations. First, check real hosts for render, keyboard, and multimedia.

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

**Check your changes**

Run one scene on each host, including unavailable features.

3,134 stars GitHub · Qt Base at 2026-12-04. [Source of indicator](https://github.com/qt/qtbase)

## Comparison with FFCrate

### Layout and model

#### `Qt / QML`

Qt Quick links QML bindings and C++/QObject models. Qt Widgets uses its controls and models.

[Project documentation](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

In FFCrate, Rust nodes and Action link the view to the typed model directly, and Scene can be published on the native host and in the semantic DOM.

[FFCrate documentation](/libraries/core/)

### Table and report

#### `Qt / QML`

Qt Model/View links model, representation and cell delegates.

[Project documentation](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

The FFCrate Table accepts typed columns and stable string keys, and the period, filter, and selection can be verified by individual scenarios in a shared scene.

[FFCrate documentation](/libraries/table/)

## Record the original behavior

Inventory QObject lifetime, QAbstractItemModel, QML bindings, Qt Quick Scene Graph and C++ modules. Specify where Linux/embedded is required.

## Port the view

Replace QML Items and QWidget with View/Node. Signals/slots match Action and Snapshots, Visual States to Styles and Transition. Leave an existing host with a dedicated surface during the transition phase.

## Data and host

Save SQLite configuration and schema. For C++ libraries, use your own ABI C narrow boundary in the receiving application and typed messages.

## Compare both versions

Compare sorting and delegates, hotkeys, system IME, screen reader and running platform before deleting the previous host.

[Project documentation](https://doc.qt.io/qt-6/qtqml-index.html)

## Libraries and tools

- [GStreamer](/migrate/qt/gstreamer/index.md)
- [Qt Quick / QML](/migrate/qt/qt-quick/index.md)
- [Qt Multimedia](/migrate/qt/qt-multimedia/index.md)
- [Embedded Slint / embedded-graphics](/migrate/qt/embedded/index.md)
- [Qt Graphs](/migrate/qt/qt-graphs/index.md)
- [Qt Model/View](/migrate/qt/qt-model-view/index.md)
- [Qt SQL](/migrate/qt/qt-sql/index.md)
- [Wayland / Linux desktop](/migrate/qt/wayland/index.md)
