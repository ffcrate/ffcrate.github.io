# Unterrichtung

Klappe einen Inhaltsabschnitt mit einer beschrifteten Schaltfläche ein oder aus.

Plattformen - macOS, Windows, iOS, Android und das Web.

[Storybook-Steuerungen](/playground/components/disclosure/) · [Eingebautes Beispiel](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## Beispiel

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## Methoden

- `new` ( `u64, u64, u64, label, content` ) - Kopf- und Balkentasten, Aktion, Titel und Inhalt.
- `open` ( `bool` ) - Verwalteter Offenlegungszustand.
- `duration_ms` ( `u32` ) - Dauer der Offenlegung, Schließung und Rotation.
- `enabled` ( `bool` ) - Verwaltet die Verfügbarkeit des Headers für Aktionen.

### Offenlegung und Turnaround

Die Inhaltshöhe und das gleiche Symbol werden animiert. Wiederholtes Drücken ändert die Richtung in der aktuellen Position. Mit der Systempräferenz für reduzierte Bewegung ist der Übergang sofort abgeschlossen.

### Status und Fokus

`open` Während des Schließens wird der Zustand des Inhalts beibehalten, und seine Elemente werden nicht mehr fokussiert und aktiv.

### Akkordeon

`Disclosure` in `Accordion` Der Besitzer des Staates wählt, ob ein Abschnitt oder mehrere geöffnet sind. Verwenden Sie separate Tasten für verschachtelte Panels.

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
