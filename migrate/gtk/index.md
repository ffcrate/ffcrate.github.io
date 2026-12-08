# GTK → FFCrate

Port one GTK view and check its actions, keyboard focus and list selection.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | Worklet and Team Line |
| `GListModel, GtkListItemFactory, SelectionModel` | VirtualRows, record key |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## Port the feature

Move one screen to the same input data.

### Widgets, properties and signals

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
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

### MainContext and Asynchrony

Save the lifespan of the native adapter in its cycle, and the bridge transmits the result to the scene through a dedicated event.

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

Close the window before the task is completed, check for cancellation.

[Example reference](/libraries/hooks/#api)

### ListView, factories and selection

Separately rewrite the line factory and the selection model.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Check your changes**

When sorting, the same record is highlighted, and the scroll remains within the new range.

[Example reference](/components/virtual-rows/)

### Libadwaita, themes and hosts

Move tokens and sizes, check the target platform's system host. For the required Linux integrations, schedule a boundary and event loop validation.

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

**Check your changes**

On a supported host, switch the theme and repeat the window size test.

[Example reference](/libraries/theme/)

1,719 GitHub · GTK mirror stars at 2026-12-04. [Source of indicator](https://github.com/GNOME/gtk)

## Comparison with FFCrate

### Interface developments

#### `GTK`

GTK uses GObject properties and signals, layouts and system event cycles.

[Project documentation](https://docs.gtk.org/gtk4/)

#### FFCrate

FFCrate builds a native window or DOM from typed Rust nodes. System tasks belong to the host, and the order of the screen can be reproduced without the OS in Testkit.

[FFCrate documentation](/libraries/core/)

### Adaptive components

#### `GTK`

Libadwaita builds adaptive GTK screens with specified visual conventions.

[Project documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate combines themes, layout and popup layers into common components. One set of tokens works when you transfer a screen from a desktop to a mobile or browser host.

[FFCrate documentation](/libraries/theme/)

## Record the original behavior

Identify GObject properties, actions, .ui/.gresource, GLib main context, and Wayland/X11/portal dependencies.

## Port the view

For the pilot, use an FFCrate-supported host, rewrite containers, signals, and ListModel. The web pilot can save the GTK product to Linux during the transfer.

## Data and host

Re-attach heavy subscriptions to owner events. Save the system registration and Linux settings from the same process while you move the screen.

## Compare both versions

Compare two-way editing, a11y for listing, file picker and restart work. On Linux, fix host-dependent requirements.

[Project documentation](https://docs.gtk.org/gtk4/)

## Libraries and tools

- [Playwright](/migrate/gtk/playwright/index.md)
- [SQLite](/migrate/gtk/sqlite/index.md)
- [GStreamer](/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/migrate/gtk/gtk-rs/index.md)
- [GLib / GObject](/migrate/gtk/glib/index.md)
- [libadwaita](/migrate/gtk/libadwaita/index.md)
- [Wayland / Linux desktop](/migrate/gtk/wayland/index.md)
