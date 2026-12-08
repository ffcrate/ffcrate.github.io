# Markup-Makros

Schreibe einen JSX-Baum in Rust. Utility-Klassen und Routendeklarationen werden beim Kompilieren geprüft.

Plattformen — macOS · Windows · Web.

`view!` setzt JSX-Tags und Props in Rust-Aufrufe um. Geschweifte Klammern enthalten gewöhnliches Rust.

`classes!` prüft Utility-Namen beim Kompilieren. `#[component]` verwendet Bindungen als Namen für Hook-Slots. `file_routes!` baut die Routentabelle aus Dateien.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate --example counter
```

Das fertige Beispiel von examples/counter.rs sammelt eine JSX-ähnliche Kennzeichnung und zeigt einen Live-Status an.

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## Verwendung

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### Markierung und Stil

- [`view!`](/api/rust/ffcrate/macro.view.html) Sammelt Container, eingebaute Steuerungen und Schichten von typisierten JSX-Tags.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) - Prüft die Dienstprogramme und gibt eine Reihe von Regeln zurück.

### Komponenten und Routen

- [`component`](/api/rust/ffcrate_macros/attr.component.html) – Verlinkt Hooks mit Slot-Namen und registriert den Namen für DevTools.
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) Erstellt eine Routentabelle aus Dateien in der Montagephase.

## Beschränkungen

- Die Abhängigkeit von Makros kommt über ffcrate. Eigenschaften und Klassen werden bei der Sammlung des Ursprungs getestet.
