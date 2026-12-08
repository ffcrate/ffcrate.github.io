# Metal → FFCrate

APIs y estándares Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | Render los recursos y un host GPU separado |
| `MTLRenderPipelineState, Metal shader` | Adaptador Vector/compositor o GPU |

## Porta la función

Recursos separados, pases de renderizado, sombreadores y sincronización. Transfiera las aplicaciones básicas a Vector/GlView, ahorre su propio gasoducto Metal como superficie de plataforma.

### Dispositivo, superficies y texturas

Guardar el propietario nativo de Surface si la escena requiere comandos de Metal. Pase comandos y tamaños claros, y enlace de la liberación de recursos al host.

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

**Verifica los cambios**

Compruebe la pérdida de superficie y el cambio de tamaño sin fuga.

### Filtros y compatibilidad visual

Para desenfocar, prueba el efecto incorporado, para tus propios sombreadores, arregla las entradas y deja el backend.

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

Compare la transparencia y la escala en una pantalla regular y Retina.

[Referencia del ejemplo](/es/components/backdrop-blur/)

## Comprueba el resultado

Compare el marco, el formato de color, el orden de liberación de recursos, y cambiar entre primer plano / segundo plano.

## Qué admite FFCrate

No hay un convertidor de sombreadores de metal común o GPU completo estable API para todos los anfitriones.

[Documentación de FFCrate](/es/api/#ffcrate-graphics) · [Fuente primaria](https://developer.apple.com/documentation/metal)
