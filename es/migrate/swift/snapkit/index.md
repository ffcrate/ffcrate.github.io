# SnapKit → FFCrate

Biblioteca · Cobertura parcial

20,345 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/SnapKit/SnapKit)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `makeConstraints, edges, priority` | Vista, cuadrícula, relleno, dimensiones |
| `updateConstraints, remakeConstraints` | Disparo de tallas, accesorios de vista |

## Porta la función

Convertir makeConstraints y actualizacionesConstraints a resolución de tamaño, indentación y asignación de espacio en View. Guardar diferentes diseños para modo compacto y amplio.

### Restricciones y alojamiento

En primer lugar, exprese el eje principal y las indentaciones, y descomponga las complejas limitaciones mutuas del grupo en contenedores anidados.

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

Compare las versiones estrechas y anchas de la pantalla.

[Referencia del ejemplo](/es/libraries/layout/)

### Limitaciones dinámicas y redimensionamiento

Cambiar el diseño a la ventana acordada. Si la geometría está animada, establece el tiempo de transición por separado.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Verifica los cambios**

Gire el dispositivo y compruebe dónde pasa el umbral del nuevo diseño.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe el texto grande, diferentes anchos, la transición entre las orientaciones y los límites del teclado.

## Qué admite FFCrate

Para restricciones arbitrarias entre ramas de árboles, se necesitarán cálculos dimensionales explícitos o un adaptador de representación nativa.

[Documentación de FFCrate](/es/libraries/layout/) · [Fuente primaria](https://snapkit.github.io/SnapKit/)
