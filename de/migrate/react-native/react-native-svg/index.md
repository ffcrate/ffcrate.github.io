# react-native-svg → FFCrate

Bibliothek · Teilabdeckung

8.020 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/software-mansion/react-native-svg)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Svg, Path, Circle, viewBox` | Vektor/Weg oder typisierte Icons |
| `Defs, ClipPath, Mask, Animated Svg` | Vektorressource, Bewegung oder Fallback |

## Funktion portieren

Demontage viewBox, Pfade, Striche, Füllungen, Clips und Steigungen. Übersetzen Sie Piktogramme durch Icon Studio, einfache animierte Geometrie in Vector und überprüfen Sie statische komplexe Zeichnungen als Ressourcen.

### Geometrie, Tags und Abmessungen

Bringen Sie die Koordinaten in das Zielansichtsfeld, färben Sie die semantische Rolle, einfache Glyphen können in Schriftarten gesammelt werden.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Änderungen überprüfen**

Grenzen und Farbe mit zwei Größen vergleichen.

[Referenz zum Beispiel](/de/components/icon/)

### Masken, Verläufe und Animationen

Dynamische Transformation mit Animation des Knotens oder der Trajektorie: Bei Masken und Filtern die Renderfähigkeiten bestätigen, falls erforderlich, das Ressourcenraster verlassen.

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

Vergleichen Sie die Kanten der Maske und das Verhalten nach dem Ändern des Themas.

[Referenz zum Beispiel](/de/libraries/animation/)

## Ergebnis prüfen

Vergleichen Sie Größen und Füllregel, eingebettete Transformationen und Frames auf zwei DPIs.

## Was FFCrate unterstützt

FFCrate importiert keinen vollständigen SVG-Szenengraphen auf jedem nativen Host.

[FFCrate-Dokumentation](/de/api/#ffcrate-graphics) · [Primärquelle](https://github.com/software-mansion/react-native-svg)
