# Rive → FFCrate

Biblioteca · Necesidad de añadir

1.275 estrellas GitHub · Rive tiempo de ejecución nativo a 2026-12-04. [Fuente del indicador](https://github.com/rive-app/rive-runtime)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Rive artboard, triggers, inputs` | Estado de Enum, Motion, Teams |
| `.riv assets, mesh, runtime` | Vector Poses o Fallback Video |

## Porta la función

Eliminar la lista de tableros de arte, máquinas estatales y entradas. Para escenas simples, mover contornos, Moción y un gráfico de transición tipo. Para los complejos, seguir exportando a un formato verificable junto con un contrato estatal.

### Parámetros de la máquina estatal

Para un activo interactivo, confirma el backend o transfiere estados simples a Escena.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Verifica los cambios**

Dar el gatillo durante la animación activa y comparar la transición.

### Exportaciones y recursos de reserva

El escenario visual básico expresa Moción. Interactividad de la composición compleja ahorra el adaptador, estático o video descomposición de acuerdo por separado.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**Verifica los cambios**

Compruebe el marco visual y el comportamiento aceptable fuera de línea.

## Comprueba el resultado

Compruebe el cambio de múltiples entradas, el marco anterior a la cancelación y la estabilidad del tamaño del patrón.

## Qué admite FFCrate

Importaciones .riv y Rive editor / integración de tiempo de ejecución no están disponibles.

[Documentación de FFCrate](/es/libraries/animation/) · [Fuente primaria](https://github.com/rive-app/rive-runtime)
