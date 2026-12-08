# MahApps.Metro → FFCrate

Bibliothek · Teilabdeckung

9.841 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/MahApps/MahApps.Metro)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | Thema, ColorRole, Klassen |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## Funktion portieren

Übertragen Sie Ressourcenwörterbuch in die Palette und Rollen. Notieren Sie sich MetroWindow, Flyouts und benutzerdefinierte Dialogoptionen und übertragen Sie sie dann in WindowSpec und Layer.

### Themen, Akzente und Ressourcen

Bewegen Sie Akzente und Rollen, überprüfen Sie Helligkeit und Kontrast unabhängig vom Systemthema.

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

Öffnen Sie das gleiche Panel in hellen und dunklen Themen.

[Referenz zum Beispiel](/de/libraries/theme/)

### MetroWindow, Flyouts und Dialoge

Passen Sie die Chromfenster und die Reihenfolge der Ebenen, einschließlich der Tastatur und Schließen.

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

Schauen Sie sich den Umzug an, maximieren und kehren Sie den Fokus von Dialog zurück.

[Referenz zum Beispiel](/de/components/dialog/)

## Ergebnis prüfen

Überprüfen Sie den Kontrast des aktiven Themas, das Fenster mit einem anderen DPI und den Übergang des Fokus zu Flyout.

## Was FFCrate unterstützt

Plattformbasierte Visualisierungen und die genaue Form der Kontrollen erfordern eine Anpassung.

[FFCrate-Dokumentation](/de/libraries/theme/) · [Primärquelle](https://github.com/MahApps/MahApps.Metro)
