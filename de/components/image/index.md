# Image

Passe ein Bild in seinen Rahmen ein und wähle den sichtbaren Ausschnitt.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/image/) · [Eingebautes Beispiel](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## Beispiel

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

## Methoden

- `src` ( `impl Into<String>` ) - Pfad zum Bild.
- `fit` ( `ImageFit` ) - Regel für die Anpassung an die zugewiesene Größe.
- `width / height` ( `f32` ) - Die Grenzen, innerhalb derer das Bild gezeichnet wird.

### Einreichen oder füllen

Vergleichen Sie `Contain` und `Cover` im interaktiven Beispiel. Der erste Modus zeigt das ganze Bild, der zweite füllt den Bereich und schneidet bei Bedarf Ränder ab. `Stretch` skaliert Breite und Höhe separat.

### Ressourcen und alternativen Texten

Geben Sie den Weg zu dem Ressourcensatz, der für den Host verfügbar ist. Für einen Inhaltbild fügen Sie `accessible_name` hinzu, um DOM die Alt-Wert erhalten zu können. Die sichtbare Teil des inline Bilds wird durch `InlineImage::crop` angegeben.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
