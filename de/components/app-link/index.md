# AppLink

Prüfe eine URI und übergib sie an die registrierte Anwendung.

Plattformen: Ein Weblink und macOS oder Windows Handler.

[Storybook-Steuerungen](/playground/components/app-link/) · [Eingebautes Beispiel](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## Beispiel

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

## Methoden

- `DeepLinks::new` ( `(scheme, authority, action)` ) - Erstellt die URI-Handlerkonfiguration.
- `DeepLinks::url` ( `&str → Option<DeepLink>` ) - Bildet eine Adresse aus Pfaden und Parametern.
- `Node::app_link` ( `&DeepLink → Node` ) - Gibt einen Link zum registrierten Schema im Browser aus.

### Rückkehr aus dem Browser

Setzen Sie das gleiche URI-Schema in der Anwendung und im Systempaket. Die Eingangseiten können eine Rückkehrslinie entladen. Der Browser und die OS verarbeiten die Öffnung eines registrierten Prozessors.

### Erlangung von Parameter

`DeepLinks` überprüft das Schema, den Empfänger und die Syntax-Adresse. Nach dem Callback überprüfen Sie die Route-Einstellung und die Sitzungsparameter separat. Wenn Sie einloggen möchten, vergleichen Sie `state` mit der Werte, die die Anwendung beim Start gespeichert hat.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
