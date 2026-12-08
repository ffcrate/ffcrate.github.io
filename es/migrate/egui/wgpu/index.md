# wgpu → FFCrate

Biblioteca · Necesita un adaptador

18,702 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/gfx-rs/wgpu)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Adapter, Surface, Device, Queue` | adaptador GPU aislado |
| `RenderPass, shaders, textures` | Vector/Canvas, Imagen, backend nativo |

## Porta la función

Separar la interfaz de pasar de render, límites de dispositivo, WGSL y colores. Mover un simple Canvas, complejo GPU renderizado dejar su propia superficie en la aplicación receptora.

### Dispositivo, encoder y superficie

Guardar el control de la GPU en su host. La escena transmite comandos y datos, y el modelo no almacena la Superficie.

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

Reproduce el tamaño, el dispositivo perdido y el cambio de formato de swapchain.

### Texturas y efectos simples

Cálculo lo que puede expresar con los gráficos incorporados. Deje a los Shaders con el oleoducto arbitrario al módulo especializado.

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

Compare alfa, perfil de color y tiempo de marco.

[Referencia del ejemplo](/es/components/backdrop-blur/)

## Comprueba el resultado

Consulte los parámetros de pérdida de contexto, re-creación de superficies, DPR, alfa y gráficos en la GPU de destino.

## Qué admite FFCrate

Ni la interfaz WGSL ni el backend WebGPU están incluidos en el FFCrate.

[Documentación de FFCrate](/es/api/#ffcrate-graphics) · [Fuente primaria](https://wgpu.rs/)
