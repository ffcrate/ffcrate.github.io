# Slint embedded / embebidos-imágenes → FFCrate

APIs y estándares · Necesidad de añadir

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `no_std, Display, Platform` | Anfitrión y protocolo de entrada de lienzos externos |
| `DrawTarget, dirty region` | Canvas, Limitación del Área de Composición |

## Porta la función

Seleccione la pantalla, RAM, entrada y velocidad de marco. Deje el directorio Rust sin std donde lo soporta, defina su propio Canvas y el traductor de marco, luego mueva una pantalla pequeña.

### Entrada, visualización y memoria

Cierre la pantalla ABI, los tipos de entrada y el presupuesto de memoria. Seleccione una pantalla antes de que la aplicación migra.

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

Medir la memoria y la entrada de latencia en un dispositivo en particular.

### Producción de píxel y actualizaciones parciales

Coloque las coordenadas, tamaños y áreas de actualización. Si no tiene un backend, ahorre la salida de la tarjeta para el adaptador.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Compruebe las esquinas de la pantalla y trabajar con un búfer mínimo.

## Comprueba el resultado

Recoge una tabla de destino, mide RAM/flash, toque latencia y re-drawing sin aceleración del hardware.

## Qué admite FFCrate

No hay BSP listo, HAL para tableros, programador y controladores de visualización en FFCrate.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
