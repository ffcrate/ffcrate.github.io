# libadwaita → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | ColorRole, Theme und Host-Modus |

## Funktion portieren

Übertragen Sie Einstellungen Zeilen, Navigation Split und Offline-Zustand zu typisierten Steuerelementen und adaptive Ansicht. Speichern Sie die üblichen Themenwechsel und Tastenkombinationen.

### Panels und Dialoge

Konvertieren Sie die Einstellungen in Abschnitte und behalten Sie die Reihenfolge der Tastatur bei. Messen Sie für einen adaptiven Stapel die Größe des Arbeitsfensters.

`dialog.rs`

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

**Änderungen überprüfen**

Check Back from Settings and Escape in bestätigung.

[Referenz zum Beispiel](/de/components/dialog/)

### Themen und Systempräferenzen

Transfer-Token und Zustandssemantik: Die Systempräferenz wird auf Host-Ebene und lokale Variationen im Baum angewendet.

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

Ändern Sie das Thema während eines offenen Dialogs.

[Referenz zum Beispiel](/de/libraries/theme/)

## Ergebnis prüfen

Überprüfen Sie das schmale und breite Fenster, kehren Sie von Details zurück und konzentrieren Sie sich auf unterstützende Technologien.

## Was FFCrate unterstützt

GNOME Aussehen und spezifische libadwaita Widgets erfordern ein eigenes Design oder GTK Erhaltung.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
