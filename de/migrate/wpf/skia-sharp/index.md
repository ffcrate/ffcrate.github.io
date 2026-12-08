# SkiaSharp → FFCrate

Bibliothek · Benötigt einen Adapter

5.654 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/mono/SkiaSharp)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | Vektor, Knoten, eingebaute Grafik |
| `SKSurface, shaders, ClipPath` | Canvas oder separater GPU-Adapter |

## Funktion portieren

Konvertieren Sie primitive Befehle von SKCanvas, legen Sie Ressourcenvorbereitung und Pixel-Benchmarks fest, setzen Sie komplexe Effekte und GPU-Shader hinter eine separat getestete Oberfläche.

### SKCanvas, Farbe und Text

Trennen Sie den statischen Pfad, die Farbe und den Text, übersetzen Sie die Vektorgeometrie in Teile, wobei das Koordinatensystem erhalten bleibt.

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

Vergleichen Sie die Außenseite der beiden DPIs.

[Referenz zum Beispiel](/de/components/icon/)

### Oberfläche, Filter und Clip

Beschreiben Sie bei komplexen Ausschnitten und Filtern das Minimum an Möglichkeiten. Verwenden Sie die eingebaute Unschärfe in dem Skript, das zu ihr passt.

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

Überprüfen Sie die Transparenz und den Schnitt am Rand der Schicht.

[Referenz zum Beispiel](/de/components/backdrop-blur/)

## Ergebnis prüfen

Überprüfen Sie auf Unschärfen / Clipping, Textmetriken, P3/sRGB, Export und Speicher.

## Was FFCrate unterstützt

Die Rasterizer- und SkiaSharp-Effekte werden in Canvas FFCrate nicht wiederverwendet.

[FFCrate-Dokumentation](/de/api/#ffcrate-graphics) · [Primärquelle](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
