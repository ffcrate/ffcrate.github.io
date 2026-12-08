# Skeleton

Reserviere beim Laden den Platz für den späteren Inhalt.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/skeleton/) · [Eingebautes Beispiel](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## Beispiel

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## Methoden

- `height / width` ( `f32` ) - Die Größe der Kappe für das zukünftige Element.
- `radius` ( `f32` ) — Rundung.

### Erhaltung der Größe

Legen Sie die Schlüssel an den gleichen Orten, wo Titel, Text und Bild erscheinen. In dem Beispiel schalten Sie die Download aus und überprüfen Sie, wie die Schlüssel durch Inhalt geändert werden.

### Animation und Semantik

Die natürliche und Web-Dreamungen berücksichtigen die Vorliebe der geringen Bewegung. Der Download-Status kann in einem Text neben dem Bereich angekündigt werden. Die Doppelung selbst ist vor dem Zugänglichkeitsbaum versteckt DOM.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
