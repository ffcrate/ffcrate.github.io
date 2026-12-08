# Gorhom Bottom Sheet → FFCrate

Bibliothek · Teilabdeckung

9113 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/gorhom/react-native-bottom-sheet)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | Bodenblatt, Schicht, Gehaltsmessung |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## Funktion portieren

Verschieben Sie Snappoints, modalen Hintergrund und Scroll-Container zu ffcrate-bottom-sheet oder Dialog für ein einfaches Skript. setzen Sie explizit Drag Ownership und Tastaturverhalten ein.

### Eingebaute Layer- und Snap-Points

Beschreiben Sie die zulässigen Positionen, maximale Größe und Platzierung für den sicheren Bereich und speichern Sie die Öffnung im Homescreen-Modell.

`bottom_sheet.rs`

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

**Änderungen überprüfen**

Schauen Sie sich kurze und lange Inhalte in beiden Orientierungen an.

[Referenz zum Beispiel](/de/components/bottom-sheet/)

### Tastatur und verschachteltes Scrollen

Bestimmen Sie die Priorität des vertikalen Scrollens und Ziehens und eines Besitzers des Tastaturlifts.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Änderungen überprüfen**

Ziehen Sie langsam die Liste und bewegen Sie dann das Panel mit geöffneter Tastatur.

## Ergebnis prüfen

Überprüfen Sie Wischen, Schnappen nach schneller Bewegung, Tastaturgröße ändern, entlassen und zurück auf iOS und Android .

## Was FFCrate unterstützt

Komplexe Interaktionen mit verschachtelten Gesten und Nicht-Standard-Snappoints werden separat überprüft.

[FFCrate-Dokumentation](/de/api/#ffcrate-bottom-sheet) · [Primärquelle](https://gorhom.dev/react-native-bottom-sheet/)
