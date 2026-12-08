# egui → FFCrate

Move one immediate-mode panel to a scene with explicit actions and stable widget keys.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | Node, Scene::view and Scene:::update |
| `Id, Memory, persistent state` | Scope::use_state and stable keys |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | desktop:: Application and WindowSpec |

## Port the feature

Move one screen to the same input data.

### Personnel construction and explicit nodes

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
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

### Status and identifiers

Select the state of the tool and the constant parameters. Store the time value in Scope. Save the images for recovery in your own format.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Check your changes**

Duplicate the panel and check the independent status of the instances.

[Example reference](/libraries/hooks/#api)

### Panel, ScrollArea and table

Move the boundaries of the panels, the height of the row, and the sorting status. Big tables are judged by the visible rows and the scroll.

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

Change the width of the window and sort the table with an active filter.

[Example reference](/libraries/table/)

### Drawing and Own Area

Translate the icon and static geometry separately from the GPU passage. If the callback draws wgpu textures, design a host surface with a clear life cycle.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Check your changes**

Compare the scale of the DPI and separate the cost of drawing from the data calculation.

[Example reference](/components/icon/)

### Embedding, windows and events

Set event loop owner, DPI source, and window status. On another window host, check platform support before replacing.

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

Roll, restore and open a second window with the correct name and focus.

[Example reference](/libraries/desktop/)

32,637 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/emilk/egui)

## Comparison with FFCrate

### Interface Life Cycle

#### `egui`

egui builds the UI in immediate mode and links the widget’s internal memory to its Id.

[Project documentation](https://github.com/emilk/egui)

#### FFCrate

FFCrate organizes keys, editable state and lifecycle in a held tree, for example, the editor retains state and focus when transferred through Portal.

[FFCrate documentation](/components/portal/)

### Browser interface

#### `egui`

egui uses eframe to run an application in a native or web environment.

[Project documentation](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate can produce semantic HTML, hydrate DOM, and use browser forms. One story directory links specific scenes to a native host.

[FFCrate documentation](/libraries/web/)

## Record the original behavior

Find all Id sources, frame input dependency, manual paint calls, egui:::Memory, and Ctrl/Command listening.

## Port the view

Rewrite CentralPanel and SidePanel as stable View/CollapsibleSidebar, galleries as FlashList. For drawing, disassemble shape, crop, coordinates and hit test by Canvas layers.

## Data and host

Save the serialized data and put the redraw load in an independent event sink. Do not store the domain model inside the temporal response or the current string index.

## Compare both versions

Compare the keyboard, DPI and window when relaying, panning a large graphic and recovering saved data after updating.

[Project documentation](https://github.com/emilk/egui)

## Libraries and tools

- [wgpu](/migrate/egui/wgpu/index.md)
- [winit](/migrate/egui/winit/index.md)
- [embedded-graphics](/migrate/egui/embedded-graphics/index.md)
- [Rive](/migrate/egui/rive/index.md)
- [egui_plot](/migrate/egui/egui-plot/index.md)
- [eframe](/migrate/egui/eframe/index.md)
- [egui_extras](/migrate/egui/egui-extras/index.md)
- [Embedded Slint / embedded-graphics](/migrate/egui/embedded/index.md)
