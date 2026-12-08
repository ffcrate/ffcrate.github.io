# AppKit → FFCrate

SDK · Needs an adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | Event Action, ElementRef |

## Port the feature

Save the tab, NSWindow, and menus to the host first.Redescribe the Node. Responder chain and transfer the system commands to Application/WindowCommand after checking.

### Window, toolbar and menu

Decompose the AppKit chrome and the content. Check the native menu, activation model and multiwindow.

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

Move the focus between the windows and call the command from the context menu.

[Example reference](/libraries/desktop/)

### Responder chain and first responder

Link scoping actions to the window. Focus delegate the host to the node key.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Check your changes**

After the child window closes, the focus returns to the parent window.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check out Cmd shortcuts, drag types, multiple DPI screens and window closure with active system dialog.

## What FFCrate supports

Third-party NSView, document workflow, and AppKit bindings require binding.

[FFCrate documentation](/libraries/desktop/) · [Primary source](https://developer.apple.com/documentation/appkit)
