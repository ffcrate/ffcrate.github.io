# winit → FFCrate

Bibliothek · Benötigt einen Adapter

6.317 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/rust-windowing/winit)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | Anwendung, WindowSpec, Teams |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | Ereignisse, ViewportSnapshot, Invalidierung |

## Funktion portieren

Schreiben Sie WindowEvent-Ereignisse, Ereignisschleifen- und Systemfenstertypen auf. Übersetzen Sie Viewport, Zeiger, Schlüssel und Lebenszyklus in Application/Scene. Für einen zusätzlichen Host können Sie Canvas implementieren und Ereignisse übertragen.

### Attribute Ereignisschleife und Fenster

Legen Sie einen einzelnen Besitzer des Zyklus fest und übersetzen Sie Fenster nach Name und Modus.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Änderungen überprüfen**

Erstellen Sie zwei Fenster und schließen Sie eines, ohne das andere zu beenden.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Ereignisse, Skalierungsfaktor und Fokus

Verknüpfen von Größe, DPI und Ausrichtung mit einer einzelnen Aufnahme.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Änderungen überprüfen**

Bewegen Sie das Fenster auf einen anderen Bildschirm und überprüfen Sie den Text und drücken Sie auf Testen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie close/suspend/resume, DPI, Clipboard, IME-Eingabe und Cursor auf jedem Betriebssystem.

## Was FFCrate unterstützt

Eigene FFCrate-Hosts haben eine engere Matrix von Plattformen.

[FFCrate-Dokumentation](/de/libraries/desktop/) · [Primärquelle](https://docs.rs/winit/latest/winit/)
