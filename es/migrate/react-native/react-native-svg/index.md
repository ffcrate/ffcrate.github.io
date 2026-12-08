# reaccion-native-svg → FFCrate

Biblioteca · Cobertura parcial

8,020 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/software-mansion/react-native-svg)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Svg, Path, Circle, viewBox` | Vector/Path o Icons Tipod |
| `Defs, ClipPath, Mask, Animated Svg` | recurso vectorial, movimiento o retroceso |

## Porta la función

Vista de conjuntoBox, caminos, trazos, rellenos, clips y gradientes. Traducir pictogramas a través de Icon Studio, geometría sencilla animada a Vector, y comprobar los dibujos complejos estáticos como recursos.

### Geometría, etiquetas y dimensiones

Traiga las coordenadas al cuadro de vista objetivo, colore el papel semántico, los glifos simples se pueden recoger en la fuente.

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

Compare los límites y el color con dos tamaños.

[Referencia del ejemplo](/es/components/icon/)

### Máscaras, gradientes y animación

Transformación dinámica con la animación del nodo o trayectoria. Para máscaras y filtros, confirme las capacidades de renderización, si es necesario, deje la raster de recursos.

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

**Verifica los cambios**

Compare los bordes de la máscara y el comportamiento después de cambiar el tema.

[Referencia del ejemplo](/es/libraries/animation/)

## Comprueba el resultado

Compare los tamaños y la regla de llenado, las transformaciones y marcos incrustados en dos DPI.

## Qué admite FFCrate

FFCrate no importa un gráfico completo de escena SVG en cada host nativo.

[Documentación de FFCrate](/es/api/#ffcrate-graphics) · [Fuente primaria](https://github.com/software-mansion/react-native-svg)
