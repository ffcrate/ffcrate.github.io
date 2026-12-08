# Select

Durchsuche gruppierte Optionen und wähle eine oder mehrere mit eigenem Auslöser aus.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/select/) · [Eingebautes Beispiel](/playground/embed/components/select/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, options: &[SelectOption]) -> Node {
    let key = cx.action("projects");
    let picker = Select::new(key, cx.action("choose"), "The car", options).multiple(true);
    // All event kinds use the picker's action ID.
    for kind in [ActionKind::Press, ActionKind::Change, ActionKind::ItemPress, ActionKind::Key] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## Methoden

- `new` ( `(key, action, label, &[SelectOption])` ) - Schlüssel, Aktion, Signatur und Optionen verfügbar.
- `multiple / searchable` ( `bool` ) - Auswahlmodus für mehrere Einträge und Filterfeld.
- `clearable / counter` ( `bool` ) - Reinigung ausgewählter Werte und Zähler.
- `popup_width / max_list_height` ( `f32` ) - Die Breite des Panels und die Höhe der Liste darin.
- `trigger / search_field / selected_content` ( `impl Into<Node>` ) - Der Inhalt einzelner Slots und der Austausch einer Schaltfläche.
- `render / update` ( `SelectState / Action and window commands` ) - Statusprojektion und Ereignisverarbeitung des Selektors.

### Eine oder mehrere Optionen

Geben Sie jedem `SelectOption` eine konstante Zahl-ID. Gruppen Sie die nahe gelegenen Optionen über `group`, fügen Sie Synonymen in `keywords` hinzu und aktivieren Sie den Rechner, wenn es für den Benutzer wichtig ist, die Anzahl der ausgewählten Aufzeichnungen zu sehen.

### Zustand und Ereignisse

Laden Sie `SelectState` anhand des Fensters und des Select-Schlüssels. Übergeben Sie in `Scene::update` Ereignis und Befehlswarteschlange an `Select::update` und speichern Sie den neuen Zustand. Lesen Sie `selected()` zum Filtern der Liste oder Speichern des Formulars.

### Ihre Button, Suche und Zeilen

`trigger` stellt ein eigenes Pressable bereit, `search_field` konfiguriert das einzeilige Feld, und `selected_content` ersetzt den Standardinhalt der Schaltfläche. `SelectOption::content` und `height` können Symbole, Beschriftungen und eine zweite Zeile anzeigen.

### Keyboard und leer Ergebnis

Vermeiden Sie sich mit den Schildkröten, wählen Sie Enter und schließen Sie Escape. Die abgeschlossenen Punkte werden verloren gehen. Für eine leere Suche können Sie eine separate Kennzeichnung über `empty_content` übertragen.

[Rust API](/api/rust/ffcrate/struct.Select.html)
