# SkiaSharp → FFCrate

Biblioteca · Necesita un adaptador

5,654 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/mono/SkiaSharp)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | Vector, Nodo, gráficos incorporados |
| `SKSurface, shaders, ClipPath` | Canvas o un adaptador GPU separado |

## Porta la función

Convertir comandos primitivos SKCanvas, establecer la preparación de recursos y parámetros de píxeles, poner efectos complejos y los sombreadores de GPU detrás de una superficie analizada por separado.

### SKCanvas, pintura y texto

Separar el camino estático, el color y el texto. Traducir la geometría vectorial en partes, manteniendo el sistema de coordenadas.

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

**Verifica los cambios**

Compare el exterior de los dos DPI.

[Referencia del ejemplo](/es/components/icon/)

### Superficie, filtros y clip

Para los clippings y filtros complejos, describa el mínimo de posibilidades. Utilice el borrón incorporado en el script que coincida con él.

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

**Verifica los cambios**

Compruebe la transparencia y la poda en el borde de la capa.

[Referencia del ejemplo](/es/components/backdrop-blur/)

## Comprueba el resultado

Comprobación de borda/clipping, métricas de texto, P3/sRGB, exportación y memoria.

## Qué admite FFCrate

Los efectos de rasterizador y SkiaSharp no se reutilizan en Canvas FFCrate.

[Documentación de FFCrate](/es/api/#ffcrate-graphics) · [Fuente primaria](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
