# Popover

Zeige ein Panel mit Überschrift und interaktivem Inhalt neben einem Anker.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/popover/) · [Eingebautes Beispiel](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## Beispiel

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## Methoden

- `new` ( `(GlobalId, key, name and other words Node` ) - Selbstschicht, Anker, Name und Inhalt.
- `placement` ( `Placement` ) - Partei relativ zum Anker.
- `on_dismiss` ( `u64` ) - Bitten Sie, das Panel zu schließen.

### Details neben dem Aufzeichnung

Zeigen Sie eine kurze Zusammenfassung oder verwandte Aktionen neben dem Button an. Geben Sie dem Panel einen Titel und kompakten Inhalt.

### Zustand der Schicht

Halten Sie den Status der Öffnung auf der Bühne und entfernen Popover nach Aktion `on_dismiss`. Um zu bestätigen, dass eine Antwort erforderlich ist, bevor Sie zurück zum Hintergrund gehen, verwenden Sie Dialog.

[Rust API](/api/rust/ffcrate/struct.Popover.html)
