# ContextMenu

Öffne ein Menü am Zeiger. Ein Untermenü bleibt offen, solange sich der Zeiger darauf zubewegt.

Die Plattformen sind macOS, Windows und Canvas/Wasm.

[Storybook-Steuerungen](/playground/components/context-menu/) · [Eingebautes Beispiel](/playground/embed/components/context-menu/)

## JSX

```rust
use ffcrate::{ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    let export = on_press(|e| e.model.set("export", "csv"));
    let actions = ContextMenu::new([MenuItem::action("Download the CSV", export)]);
    view! { <Column context_menu={actions} class="p-4"><Text text="Report"/></Column> }
}
```

## Beispiel

```rust
use ffcrate::{ColorRole, ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn context_menu(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| String::from("Select the format of download"));
    let csv = on_press(|e| {
        status.set(e, String::from("CSV format selected"))
    });
    let menu = ContextMenu::new([MenuItem::submenu("Export", [MenuItem::action("CSV", csv)])]);
    view! {
        <Column height={96.0} padding={13.0} gap={6.0} radius={8.0}
                background_role={ColorRole::AccentSoft} context_menu={menu}>
            <Text text="Right click on the report"/>
            <Text text={status.get().as_str()}/>
        </Column>
    }
}
```

## Methoden

- `ContextMenu::new` ( `Iterable<MenuItem>` ) — Top-Level-Elemente.
- `MenuItem::action / submenu` ( `(Text, u64) / (Text, points)` ) - Aktion einer Szene oder einer verschachtelten Gruppe.
- `style` ( `MenuStyle` ) - Farben und Geometrie des nativen Menüs.

### Gruppen und eingeführte Aktionen

Verknüpfen Sie das Menü an eine Region oder ein Aufzeichnung. Verwenden Sie `MenuItem::submenu` für die Kommando-Gruppe und `separator` für die visuelle Trennung. In dem Beispiel öffnet sich das Menü mit der rechten Maus-Taste.

### Anleitung und Tastatur

Das Menü hält die offene Ersatz, während der Indikator nach den eingegebenen Punkten in die Diagonal bewegt. Die Schüsse bewegen den Fokus, Enter führt eine Aktion, Escape schließt das Menü.

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
