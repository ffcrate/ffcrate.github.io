# embebidos-imágenes → FFCrate

Biblioteca · Necesita un adaptador

1,355 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/embedded-graphics/embedded-graphics)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | Vector/Canvas, backend de hardware |
| `Display, OriginDimensions, framebuffer` | display-line |

## Porta la función

Seleccione el controlador de pantalla y convierta las operaciones de dibujo en una implementación de Canvas. Comience con una pantalla pequeña con teclas estables y ajuste la entrada, tamaño de marco y memoria.

### Primitivos, coordenadas y color

Guardar resolución, geometría y formato bit. Los iconos más simples se pueden expresar en términos comunes; comprobar la compatibilidad de salida en la pantalla.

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

Compare los bordes de la figura y el alfa en la paleta de destino.

[Referencia del ejemplo](/es/components/icon/)

### Marco, memoria y adaptador del dispositivo

Determinar el formato de marco y el orden de las llamadas del conductor. Experimentarás la interacción de una pantalla piloto antes de cambiar el resto de la interfaz de usuario.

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

Compruebe la limitación de memoria y la entrada sin un host de ventana.

## Comprueba el resultado

Medir la RAM, el presupuesto de marco y el tiempo de respuesta de entrada en una junta específica.

## Qué admite FFCrate

El tablero y el framebuffer requieren su propio anfitrión.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
