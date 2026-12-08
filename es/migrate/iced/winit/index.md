# winit → FFCrate

Biblioteca · Necesita un adaptador

6,317 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/rust-windowing/winit)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | Aplicación, Ventanas, equipos |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | Eventos, ViewportSnapshot, invalidación |

## Porta la función

Escribe abajo WindowEventos eventos, circuito de eventos y tipos de ventana del sistema. Traducir el puerto, puntero, llaves y ciclo de vida a Application/Scene. Para un anfitrión adicional, puedes implementar Canvas y transferir eventos.

### Loop de evento y atributos de ventana

Establecer un único propietario del ciclo y traducir ventanas por nombre y modo. Si el winit se guarda, incrustar la escena a través del límite anfitrión.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Verifica los cambios**

Crear dos ventanas y cerrar uno sin terminar el otro.

[Referencia del ejemplo](/es/libraries/desktop/)

### Eventos, factor de escala y enfoque

Redraw solicita después de cambiar el modelo o la geometría de host.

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

Mueva la ventana a otra pantalla y compruebe el texto y haga las pruebas.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Verifique el cierre/suspend/resume, DPI, portapapeles, entrada IME y cursor en cada sistema operativo.

## Qué admite FFCrate

Los anfitriones FFCrate tienen una matriz más estrecha de plataformas.

[Documentación de FFCrate](/es/libraries/desktop/) · [Fuente primaria](https://docs.rs/winit/latest/winit/)
