# Select

Search grouped options and select one or several with a customizable trigger.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/select/) · [Built-in example](/playground/embed/components/select/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, options: &[SelectOption]) -> Node {
    let key = cx.action("projects");
    let picker = Select::new(key, cx.action("choose"), "The car", options).multiple(true);
    // All event kinds use the picker's action ID.
    for kind in [ActionKind::Press, ActionKind::Change, ActionKind::ItemPress, ActionKind::Key] {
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

## Example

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

## Methods

- `new` (`(key, action, label, &[SelectOption])`) — Key, action, signature and options available.
- `multiple / searchable` (`bool`) — Multiple entries selection mode and filter field.
- `clearable / counter` (`bool`) — Purification of selected values and counter.
- `popup_width / max_list_height` (`f32`) — The width of the panel and the height of the list inside it.
- `trigger / search_field / selected_content` (`impl Into<Node>`) — The contents of individual slots and the replacement of a button.
- `render / update` (`SelectState / Action and window commands`) — Status projection and event processing of the selector.

### One or more options

Give each `SelectOption` a permanent number ID. Group the neighboring options through `group`, add synonyms to `keywords` and turn the calculator on if it is important for the user to see the number of selected records.

### State and events

Load `SelectState` using the window and Select keys. In `Scene::update`, pass the event and command queue to `Select::update` and save the new state. Read `selected()` to filter the list or save the form.

### Your button, search and lines

`trigger` provides a custom Pressable, `search_field` configures the single-line input, and `selected_content` replaces the default button content. `SelectOption::content` and `height` can show an icon, a label, and a second line.

### Keyboard and empty result

Moving the shells, select Enter and close Escape. The locked points are missed. For empty search, you can transfer a separate mark through `empty_content`.

[Rust API](/api/rust/ffcrate/struct.Select.html)
