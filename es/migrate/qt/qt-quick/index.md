# Qt Quick / QML → FFCrate

UI-tulkit · Recubrimiento parcial

301 estrellas GitHub · Qt Declarativo al 2026-12-04. [Fuente del indicador](https://github.com/qt/qtdeclarative)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Item, Rectangle, anchors, property` | Ver, Parámetros y Roles |
| `State, Transition, NumberAnimation` | Parámetros de Moción y Pose/Timing |

## Porta la función

Reescribir propiedades, señales y cronología en Escena y transición. Para la fijación de propiedades, calcula el valor en la imagen, el compositor Qt existente deja para superficies aisladas.

### Componentes, encuadernaciones y anclas

Transferir las dimensiones y propiedades a las entradas explícitas Rust. Reemplazar las dependencias de Anchor con un diseño donde la geometría es confirmada por la prueba.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Verifica los cambios**

Cambia el ancho, compara el enlace con la frontera derecha.

[Referencia del ejemplo](/es/libraries/layout/)

### Estados, transición y comportamiento

Escribe tu estado de entrada y postura, y lo que sucede cuando cambias tu objetivo. Para una línea de tiempo compleja, selecciona algunas transiciones.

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

En medio de la animación, cambie el objetivo y compare el resultado.

[Referencia del ejemplo](/es/libraries/animation/)

## Comprueba el resultado

Revise la velocidad de transición y reverso, dimensiones de diseño QML, multi-touch, IME y enfoque.

## Qué admite FFCrate

QML intérprete y QWidget no son parte de FFCrate .

[Documentación de FFCrate](/es/libraries/animation/) · [Fuente primaria](https://doc.qt.io/qt-6/qtquick-index.html)
