# Slint → FFCrate

Port a Slint component's properties, callbacks and list model into the Rust scene.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `export component, in property, callback` | view!, Rust-Arguments, Action |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | Canvas host, hardware adapter |

## Port the feature

Move one screen to the same input data.

### Components, Properties and Callbacks

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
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

### Vertical and horizontal containers

Move the spacing, padding, minimum-size and stretch, then measure the grid at the original resolutions.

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

Check the width of the cells at a small width and increase the font size.

[Example reference](/libraries/layout/)

### Binding, model and repeaters

Remove hidden computations from property binding, calculate from explicit inputs. For an array, take a stable key from the value.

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

**Check your changes**

Modify an element of the existing model, check the filter and position.

[Example reference](/libraries/hooks/#api)

### Window and event delivery

Assign events to a specific window and keep the order of updates. When embedded in an existing cycle, identify the owner of the commands.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Check your changes**

Press the button from two windows and check where the state changes.

### Built-in host and prototyping

First, confirm the available host, input and display. For a non-standard controller, lock the protocol and leave the hardware render on the old side until the adapter is checked.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Measure the memory and frame rate on the board and check for the loss of a touch.

24,812 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/slint-ui/slint)

## Comparison with FFCrate

### Screen description

#### `Slint`

Slint describes properties, callbacks, and a visual tree in .slint, pairing them with Rust or C++ code.

[Project documentation](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

FFCrate describes the tree through Rust and view! with Rust-type verification. User widget can be written in the same file as the handler of its state.

[FFCrate documentation](/libraries/macros/)

### Native and browser-based output

#### `Slint`

Slint allows you to select various output interfaces, including those under embedded.

[Project documentation](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

Native FFCrate hosts read a common Canvas tree, and the web host projects semantics into the DOM and exports pages from the same code.

[FFCrate documentation](/libraries/web/)

## Record the original behavior

Disassemble the component from public properties, callbacks, StandardListView, and state/transition. Remove the minimum window size and platform builds.

## Port the view

Collect View/Node and widgets, transfer property binding to a computable value, callback to Action. Declare transition or Motion separately and save the keys to dynamic lists.

## Data and host

Connect the shared Rust domain directly, replace the window and the event loop. For the microcontroller, prepare the Canvas and input adapter for a specific board.

## Compare both versions

Compare 1×/2× scale, focus order and layout phase counter. For MCUs, require RAM measurement, binary size and refresh cycle on the board.

[Project documentation](https://docs.slint.dev/latest/docs/slint/)

## Libraries and tools

- [embedded-graphics](/migrate/slint/embedded-graphics/index.md)
- [Embedded Slint / embedded-graphics](/migrate/slint/embedded/index.md)
- [Slint Interpreter](/migrate/slint/slint-interpreter/index.md)
- [Slint Model / ModelRc](/migrate/slint/slint-model/index.md)
- [Wayland / Linux desktop](/migrate/slint/wayland/index.md)
