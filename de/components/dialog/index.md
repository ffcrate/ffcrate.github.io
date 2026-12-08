# Dialog

Halte den Tastaturfokus im modalen Dialog und gib ihn beim Schließen an den Auslöser zurück.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/dialog/) · [Eingebautes Beispiel](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Beispiel

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## Methoden

- `new` ( `GlobalId Title and content` ) - Zentriert die Modalleiste und verwendet den Titel als Namen.
- `on_dismiss` ( `u64` ) — Wirkung des Schließungsantrags.
- `dismiss_on_outside` ( `bool` ) - Ermöglicht es Ihnen, den Dialog zu schließen, indem Sie auf den Hintergrund klicken.

### Bestätigung oder kurze Form

Geben Sie dem Dialog einen bestimmten Titel und zwei verständliche Kommen. Öffnen Sie es aus `Scene::update`. Speicherung, Löschung und Schließung ändern eine Status-Wert in einem Modell.

### Fokus und Hintergrund

Der offenen Dialog hält die Tastaturfokus innerhalb der Modallager. Nach dem Schließen kehrt die Fokus wieder zum Element zurück, das sie geöffnet hat. Verarbeiten `on_dismiss` um Escape zu schließen.

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
