# Qt Quick / QML → FFCrate

UI-Tulkit · Teilbeschichtung

301 Sterne GitHub · Qt Erklärung bei 2026-12-04. [Indikatorquelle](https://github.com/qt/qtdeclarative)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Item, Rectangle, anchors, property` | Ansicht, Parameter und Rollen |
| `State, Transition, NumberAnimation` | Bewegungs- und Pose-/Timingparameter |

## Funktion portieren

Rewrite properties, signals and timeline in Scene and transition. For property binding, calculat the value in the image, the existing Qt compositor leave for insulating surfaces.

### Teile, Bindungen und Anker

Übertragen Sie die Abmessungen und Eigenschaften auf explizite Rust-Eingaben; Ersetzen Sie die Ankerabhängigkeiten durch ein Layout, bei dem die Geometrie durch den Test bestätigt wird.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Ändern Sie die Breite, vergleichen Sie die Bindung an den rechten Rand.

[Referenz zum Beispiel](/de/libraries/layout/)

### Staaten, Übergänge und Verhalten

Notieren Sie sich Ihren Eintrittszustand und Ihre Haltung und was passiert, wenn Sie Ihr Ziel ändern. Wählen Sie für eine komplexe Zeitleiste einige Übergänge aus.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Ändern Sie in der Mitte der Animation das Ziel und vergleichen Sie das Ergebnis.

[Referenz zum Beispiel](/de/libraries/animation/)

## Ergebnis prüfen

Überprüfen Sie die Übergangsgeschwindigkeit und umgekehrt, QML-Layout-Dimensionen, Multi-Touch, IME und Fokus.

## Was FFCrate unterstützt

QML-Interpreter und QWidget sind nicht Teil von FFCrate.

[FFCrate-Dokumentation](/de/libraries/animation/) · [Primärquelle](https://doc.qt.io/qt-6/qtquick-index.html)
