# ContextMenu

Open a menu beside the pointer. Keep a submenu open while the pointer moves toward it.

The platforms are macOS, Windows and Canvas/Wasm.

[Storybook Controls](/playground/components/context-menu/) · [Built-in example](/playground/embed/components/context-menu/)

## JSX

```rust
use ffcrate::{ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    let export = on_press(|e| e.model.set("export", "csv"));
    let actions = ContextMenu::new([MenuItem::action("Download the CSV", export)]);
    view! { <Column context_menu={actions} class="p-4"><Text text="Report"/></Column> }
}
```

## Example

```rust
use ffcrate::{ColorRole, ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn context_menu(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| String::from("Select the format of download"));
    let csv = on_press(|e| {
        status.set(e, String::from("CSV format selected"))
    });
    let menu = ContextMenu::new([MenuItem::submenu("Export", [MenuItem::action("CSV", csv)])]);
    view! {
        <Column height={96.0} padding={13.0} gap={6.0} radius={8.0}
                background_role={ColorRole::AccentSoft} context_menu={menu}>
            <Text text="Right click on the report"/>
            <Text text={status.get().as_str()}/>
        </Column>
    }
}
```

## Methods

- `ContextMenu::new` (`Iterable<MenuItem>`) — Top-level items.
- `MenuItem::action / submenu` (`(Text, u64) / (Text, points)`) — Action of a scene or nested group.
- `style` (`MenuStyle`) — Colors and geometry of the native menu.

### Groups and invested actions

Link the menu to a area or record. Use `MenuItem::submenu` for the group of commands and `separator` for visual separation. In the example menu opens with the right mouse button.

### Instructions and keyboard

The menu keeps the open replacement as long as the indicator moves to the inserted points by diagonal. Shooters move the focus, Enter performs the action, Escape closes the menu.

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
