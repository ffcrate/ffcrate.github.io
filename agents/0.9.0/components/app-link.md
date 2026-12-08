# AppLink

Validate a URI and pass it to the application registered to open it.

Platforms: A web link and macOS or Windows handler.

[Storybook Controls](/playground/components/app-link/) · [Built-in example](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## Example

```rust
use ffcrate::{Align, BuiltinIcon, DeepLinks, GlobalId, IconSize, Node, component, hooks::Scope, view};

#[component]
fn app_link(cx: &mut Scope<'_>) -> Node {
    let stage = use_state(|| 0_u8);
    let open = on_press(|e| stage.set(e, 1));
    let confirm = on_press(|e| stage.set(e, 2));
    let cancel = on_press(|e| stage.set(e, 0));
    let links = DeepLinks::new("ffcrate-preview", "app", open).unwrap();
    let link = links.url("/session?state=verified").unwrap();
    let trigger = view! {
        <AppLink link={&link} key={open} action={open}>
            <Row align={Align::Center} gap={4.0}>
                <Text text="Open app"/>
                {BuiltinIcon::ExternalLink.render(IconSize::Xs)}
            </Row>
        </AppLink>
    };
    let content = match *stage.get() {
        1 => Some(view! {
            <Dialog id={GlobalId::new(36)} title="Open the application?" on_dismiss={cancel}>
                <Button key={confirm} action={confirm} label="Continued"/>
            </Dialog>
        }),
        2 => Some(view! { <Text text={format!("Received link {}", link.path())}/> }),
        _ => None,
    };
    view! {
        <View class="items-center gap-2">{trigger}{content}</View>
    }
}
```

## Methods

- `DeepLinks::new` (`(scheme, authority, action)`) — Creates the URI handler configuration.
- `DeepLinks::url` (`&str → Option<DeepLink>`) — Forms an address from paths and parameters.
- `Node::app_link` (`&DeepLink → Node`) — Outputs a link to the registered scheme in the browser.

### Return from the browser

Set the same URI scheme in the application and system package. The entry end page can remove a return link. The browser and the OS process the opening of the registered processor.

### Obtaining Parameters

`DeepLinks` check the scheme, receiver and syntax address. After receiving callback separately check the route designation and session parameters. To enter, compare `state` with the value that the application saved when it started.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
