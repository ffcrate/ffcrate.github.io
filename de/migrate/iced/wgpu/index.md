# wgpu → FFCrate

Bibliothek · Benötigt einen Adapter

18.702 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/gfx-rs/wgpu)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Adapter, Surface, Device, Queue` | isolierter GPU-Adapter |
| `RenderPass, shaders, textures` | Vector/Canvas, Image, natives Backend |

## Funktion portieren

Trennen Sie die Schnittstelle von Render-Pass, Gerätelimits, WGSL und Farben. Bewegen Sie einen einfachen Canvas, komplexen GPU-Renderer, verlassen Sie Ihre eigene Oberfläche in der empfangenden Anwendung.

### VORRICHTUNG, ENCODIERER UND OBERFLÄCHE

Speichern Sie die Kontrolle über die GPU auf ihrem Host. Die Szene überträgt Befehle und Daten und das Modell speichert die Oberfläche nicht.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Änderungen überprüfen**

Play ändert die Größe, verlorenes Gerät und ändert das Swapchain-Format.

### Texturen und einfache Effekte

Berechnen Sie, was Sie mit den eingebauten Grafiken ausdrücken können. Lassen Sie die Shaders mit der beliebigen Pipeline zum spezialisierten Modul.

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

Vergleichen Sie Alpha, Farbprofil und Frame-Zeit.

[Referenz zum Beispiel](/de/components/backdrop-blur/)

## Ergebnis prüfen

Überprüfen Sie auf Kontextverlust, Oberflächenwiedererstellung, DPR, Alpha und Grafik-Benchmarks für die Ziel-GPU.

## Was FFCrate unterstützt

Weder die WGSL-Schnittstelle noch das WebGPU-Backend sind im FFCrate enthalten.

[FFCrate-Dokumentation](/de/api/#ffcrate-graphics) · [Primärquelle](https://wgpu.rs/)
