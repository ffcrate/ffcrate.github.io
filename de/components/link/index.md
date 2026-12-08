# Link

Öffne eine Seite oder Ressource mit der Semantik eines HTML-Links.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/link/) · [Eingebautes Beispiel](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## Beispiel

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

## Methoden

- `href` ( `impl Into<String>` ) - Relativer Pfad oder absolute HTTP(S)-Adresse.
- `text / accessible_name` ( `impl Into<String>` ) - Zuweisung eines Verweises im Klartext oder im zugänglichen Namen.

### Adresse der Benennung

Wählen Sie eine Link für den Übergang zu einem Dokument oder einer Seite aus. Verwenden Sie einen Text, aus dem der Übergangs-Adressor verstanden wird. Für die Kommande auf der aktuellen Bildschirm passt Button.

### Routing

Der Semantic Web Renderer zieht eine Verbindung von `href`. Der Host Storybook übernimmt die üblichen Übergangswege und die externen Adressen verlässt den Browser.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
