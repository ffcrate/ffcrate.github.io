# Metall → FFCrate

APIs und Standards benötigen einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | Render-Ressourcen und ein separater GPU-Host |
| `MTLRenderPipelineState, Metal shader` | Vektor/Komposit oder GPU-Adapter |

## Funktion portieren

Separate Ressourcen, Render-Pässe, Shader und Synchronisation. Übertragen Sie die Basisanwendungen auf Vector/GlView, speichern Sie Ihre eigene Metal-Pipeline als Plattformoberfläche.

### Vorrichtung, Oberflächen und Texturen

Speichern Sie den nativen Surface-Besitzer, wenn die Szene Metal-Befehle erfordert, geben Sie Befehle und Größen frei und verknüpfen Sie die Ressourcenfreigabe mit dem Host.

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

Überprüfen Sie den Oberflächenverlust und die Größenänderung ohne Leckage.

### Filter und visuelle Kompatibilität

Um zu verwischen, versuchen Sie den eingebauten Effekt für Ihre eigenen Shader, beheben Sie die Eingaben und lassen Sie das Backend.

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

Vergleichen Sie Transparenz und Skalierung auf einem regulären und Retina-Display.

[Referenz zum Beispiel](/de/components/backdrop-blur/)

## Ergebnis prüfen

Vergleichen Sie Frame, Farbformat, Ressourcenfreigabereihenfolge und wechseln Sie zwischen Vordergrund / Hintergrund.

## Was FFCrate unterstützt

Es gibt keinen gewöhnlichen Metal Shader Konverter oder stabile Full GPU API für alle Hosts.

[FFCrate-Dokumentation](/de/api/#ffcrate-graphics) · [Primärquelle](https://developer.apple.com/documentation/metal)
