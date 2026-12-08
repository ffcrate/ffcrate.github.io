# shadcn/ui → FFCrate

Bibliothek · Teilabdeckung

129.902 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/shadcn-ui/ui)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `components.json, CSS variables, cva` | Thema, ColorRole, Komponentenparameter |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## Funktion portieren

Führen Sie den generierten Quellcode in Ihrem Projekt durch. Bringen Sie die Design-Token zu Rollen, Varianten zu den Schaltflächen-/Ansichtseinstellungen. Dialog und Dropdown von Ihren Komponenten.

### Generierte Quellen und Token

Lesen Sie die Originalkomponenten innerhalb der Anwendung.Varianten berechnet durch cva, geben Sie Attribute und Ihre eigenen Rust Funktionen weiter.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Vergleichen Sie visuelle Varianten und Deaktivierungszustände in beiden Themen.

[Referenz zum Beispiel](/de/libraries/theme/)

### Manueller Austausch von Bauteilen

Sammeln Sie den gleichen Satz von FFCrate-Knoten und überprüfen Sie die Handler, und die Drittanbieter-Registrierung liest den neuen Code nicht mehr.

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

Überprüfen Sie das Öffnen, die Interaktion mit der Tastatur und das Schließen der Schicht.

[Referenz zum Beispiel](/de/components/bottom-sheet/)

## Ergebnis prüfen

Überprüfen Sie den Zustand der Tastatur, den Kontrast beider Themen und den Tisch auf einem kleinen mobilen Bildschirm.

## Was FFCrate unterstützt

Die Paketregistrierung und der automatische Import von UI-Komponenten sind nicht portabel.

[FFCrate-Dokumentation](/de/libraries/theme/) · [Primärquelle](https://ui.shadcn.com/docs)
