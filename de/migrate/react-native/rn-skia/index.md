# React Native Skia → FFCrate

Bibliothek · Teilabdeckung

8.799 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/wcandillon/react-native-skia)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | Render-Befehle, BackdropBlur, GPU-Adapter |

## Funktion portieren

Zerlegen Sie Canvas in Pfad, Bilder, Text, Clip und Komposition. Übersetzen Sie einfache Geometrie in Vector/Canvas, überprüfen Sie Shader in ffcrate-graphics und spezifischem Backend.

### Geometrie, Text und Leinwand

Zerlegen Sie das Bild in einfache Geometrie, Bilder und Text. Vektorsymbole können als Vektor oder Schriftart eingegeben werden.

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

Vergleichen Sie das Bild mit einem anderen DPI und der Schriftskala.

[Referenz zum Beispiel](/de/components/icon/)

### Clipping, Filter und Shader

Für die eingebaute Unschärfe, überprüfen Sie die Grenzen und Kosten der Neuzeichnung. Runtime Shader-Transfer auf das unterstützte Backend oder hinterlassen Sie den GPU-Adapter.

`backdrop_blur.rs`

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

**Änderungen überprüfen**

Machen Sie einen Scroll-Schuss und vergleichen Sie die Grenzen des Effekts.

[Referenz zum Beispiel](/de/components/backdrop-blur/)

## Ergebnis prüfen

Überprüfen Sie die Benchmarks für verschiedene DPIs, Farbprofil, Textskala und Rahmenbudget.

## Was FFCrate unterstützt

Die vollständigen Skia API, SVG-Effekte und plattformübergreifende Laufzeitshader sind nicht vorgesehen.

[FFCrate-Dokumentation](/de/api/#ffcrate-graphics) · [Primärquelle](https://github.com/Shopify/react-native-skia)
