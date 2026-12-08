# NavigationStack

Öffne einen neuen Bildschirm und stelle beim Zurückgehen den Zustand des vorherigen wieder her.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/navigation-stack/) · [Eingebautes Beispiel](/playground/embed/components/navigation-stack/)

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let back = on_press(|e| { NavigationStack::load(e.model, window, "report", "list").pop(e.model); });
    let pages = NavigationStack::load(cx.model(), window, "report", "list");
    pages.render(|screen| view! { <Column gap={10.0}>
        <Text text={screen.route()}/>
        <Button key={back} action={back} label="Back to" enabled={pages.can_pop()}/>
    </Column> })
}
```

## Beispiel

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

## Methoden

- `load` ( `(&Model, window, name, root route)` ) - Laden Sie einen separaten Fensterstapel.
- `push / replace` ( `(&mut Model and the route` ) - Erstellt eine neue Instanz des Bildschirms.
- `pop / pop_to_root` ( `&mut Model` ) - Gibt gespeicherte Bildschirme zurück und löscht aufgenommene Aufnahmen.
- `render` ( `fn(&Screen) → Node` ) - Erstellt einen aktiven Bildschirmbaum durch die übertragene Schaltung.

### Zustand der Besuch

Öffnen Sie Details, erstellen Sie eine zweite Exemplar von Details und gehen Sie zurück `Screen::key` gibt Editoren und Scrolls einzelne Schlüssel für jede Besuch, auch wenn die Route entspricht.

### Operationen mit Steak

`push` fügt ein Kopium hinzu, `pop` stellt das vorherige mit seinem Zustand zurück, `replace` schafft ein neues Kopium an der gleichen Tiefe. `pop_to_root` löscht die oberen Aufzeichnungen und ihre Werte. Für URL verwenden Sie Link und Datei-Routes.

[Rust API](/api/rust/ffcrate/struct.NavigationStack.html)
