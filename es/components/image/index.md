# Image

Ajusta una imagen al marco y elige qué región mostrar.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/image/) · [Ejemplo incorporado](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## Ejemplo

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

## Métodos

- `src` ( `impl Into<String>` ) — Camino a la imagen.
- `fit` ( `ImageFit` ) — Regla para ajustarse al tamaño asignado.
- `width / height` ( `f32` ) — Los límites dentro de los cuales se dibuja la imagen.

### Inscribir o rellenar

Compara `Contain` y `Cover` en el ejemplo interactivo. El primero muestra la imagen completa y el segundo rellena el área, con recorte si hace falta. `Stretch` escala el ancho y el alto de forma independiente.

### Recursos y texto alternativo

Para la imagen de contenido, añade `accessible_name` para que DOM reciba el valor alt. La zona visible de la imagen en línea se especifica a través de `InlineImage::crop`.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
