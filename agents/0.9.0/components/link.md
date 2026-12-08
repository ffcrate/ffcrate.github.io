# Link

Open a page or resource using the semantics of an HTML link.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/link/) · [Built-in example](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## Example

```rust
use ffcrate::{Align, BuiltinIcon, ColorRole, IconSize, Node, WindowCommand, component, hooks::Scope, view};

#[component]
fn link(cx: &mut Scope<'_>) -> Node {
    let open = on_press(|e| {
        e.commands
            .push(WindowCommand::OpenBrowser("/guides/start/".into()))
    });
    view! {
        <Column align={Align::Center}>
            <Link key={open} action={open} href="/guides/start/">
                <Row align={Align::Center} gap={4.0}>
                    <Text text="The launch guide" color_role={ColorRole::Accent}/>
                    {BuiltinIcon::ExternalLink.render(IconSize::Xs).color_role(ColorRole::Accent)}
                </Row>
            </Link>
        </Column>
    }
}
```

## Methods

- `href` (`impl Into<String>`) — Relative path or absolute HTTP(S) address.
- `text / accessible_name` (`impl Into<String>`) — Assigning a reference in plain text or accessible name.

### Address of appointment

Select a link to switch to a document or page. Use the text from which the transition address is understood. The current screen command will fit Button.

### Routing

The semantic web render removes the link from `href`. the host Storybook captures the usual transitions on its routes, and the external addresses leave the browser.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
