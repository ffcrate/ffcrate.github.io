# Reaccionar Skia nativa → FFCrate

Biblioteca · Cobertura parcial

8,799 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/wcandillon/react-native-skia)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | Render comandos, BackdropBlur, adaptador GPU |

## Porta la función

Decomposar las islas en el Camino, las imágenes, el texto, el clip y la composición. Traducir geometría simple a Vector/Canvas, ver los sombreadores en ffcrate-graphics y el backend específico.

### Geometría, texto y lienzo

Desmontar la imagen en geometría simple, imágenes y texto. Los iconos vectoriales se pueden poner como fuente vectorial o tipográfica.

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

Compare la imagen con otro DPI y la escala de fuentes.

[Referencia del ejemplo](/es/components/icon/)

### Clipping, filtros y sombreadores

Para el borrón incorporado, compruebe los límites y el costo de rederezar. Transfiere el sombreador de tiempo de ejecución al backend compatible o deje atrás el adaptador GPU.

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

Ejecute un desplazamiento y compare los límites del efecto.

[Referencia del ejemplo](/es/components/backdrop-blur/)

## Comprueba el resultado

Compruebe los parámetros de referencia en diferentes DPI, perfil de color, escala de texto y presupuesto de marco.

## Qué admite FFCrate

No se proporcionan los efectos completos de Skia API , SVG y los tonos de tiempo de ejecución multiplataforma.

[Documentación de FFCrate](/es/api/#ffcrate-graphics) · [Fuente primaria](https://github.com/Shopify/react-native-skia)
