# Popup

Öffne eine einfache Ebene neben dem Steuerelement, an dem sie verankert ist.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/popup/) · [Eingebautes Beispiel](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Beispiel

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## Methoden

- `new` ( `(GlobalId, u64, impl Into<Node>)` ) - Stable Layer ID, Ankerschlüssel und Inhalt.
- `placement` ( `Placement` ) - Bevorzugte Seite der Panel-Platzierung.
- `on_dismiss / pass_through_on_outside` ( `u64 / bool` ) - Schließaktion und externe Cliquenübertragung.

### An ein Element binden

Speichern Sie den Schlüssel des Buttones und zeigen Popup während der Aktivierung. Die Position wird in Bezug auf die sichtbare Fensterfläche berechnet. In dem Beispiel wählen Sie eine Seite aus und öffnen Sie eine Schicht.

### Schließung und externes Klicken

Verarbeiten Sie `on_dismiss`, um die Ebene bei Escape oder einem Klick außerhalb zu entfernen. Mit `pass_through_on_outside(true)` kann derselbe Klick ein benachbartes Element aktivieren.

[Rust API](/api/rust/ffcrate/struct.Popup.html)
