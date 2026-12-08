# Unterblatt

Öffne ein Panel von unten mit Rastpositionen, scrollbarem Inhalt und Tastaturanpassung.

Plattformen - macOS, Windows, iOS, Android und das Web.

[Storybook-Steuerungen](/playground/components/bottom-sheet/) · [Eingebautes Beispiel](/playground/embed/components/bottom-sheet/)

Verwendete Bibliotheken sind ffcrate-bottom-sheet.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## Beispiel

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

## Methoden

- `new` ( `(GlobalId, u64, &str, &[Detent])` ) — Panel-Kennung, Aktionsbereich, verfügbarer Name und Position.
- `render` ( `(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)` ) - Sammelt ein Panel mit einem Hut, einer Liste und einem Keller.
- `update` ( `(&mut State, &Action, Size, Edges)` ) - Verarbeitet Drag & Drop und gibt das getippte Ereignis zurück.
- `mode` ( `Mode` ) - Modale oder dauerhaft verfügbare Schicht.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape` ( `bool` ) - Konfiguriert die Gründe für die Schließung unabhängig.
- `sequential` ( `bool` ) - Beschränkt den Swipe auf eine benachbarte Position.

### Panelpositionen

Stellen Sie Detent::Points oder Detent::Fraction in aufsteigender Reihenfolge ein. Zustand speichert den Index. Wählen Sie eine Position über snap_to oder ziehen Sie den Stift.

### Tastatur und Scrollen

Das Panel erhebt sich über die Tastatur, und der Inhalt wird zwischen der festen Kappe und dem Keller gescrollt, und nach dem Verstecken der Tastatur kehrt das Panel in die ausgewählte Position zurück.

### Modales Regime und Ereignisse

Mode::Modal behält den Fokus innerhalb des Panels. Mode::Persistent ermöglicht es Ihnen, mit dem Bildschirm zu interagieren. Change::Dismissed meldet, dass es das Panel geschlossen hat.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
