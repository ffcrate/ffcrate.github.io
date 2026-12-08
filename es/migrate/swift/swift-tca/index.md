# La Arquitectura Composable → FFCrate

Biblioteca · Cobertura parcial

15,047 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/pointfreeco/swift-composable-architecture)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Reducer, StoreOf, Action` | Modelo tipo y reducción pura |
| `@Dependency, TestStore, Effect.cancel` | Servicios y Equipos Controlados |

## Porta la función

Match Reducer, Action and State con la actualización tipod. Para las tiendas de alcance, defina la transmisión de eventos desde la escena infantil, haga los efectos comandos de cancelación explícitos por ID.

### Estado, acción y reducción

Guardar el enum de acciones y descomponer las áreas estatales. Efectos de salida en los comandos de aplicación.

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

Ejecute una secuencia de acciones en dos implementaciones.

### Dependencias, Tienda de Pruebas y Cancelación

Reemplazar la fuente externa con una implementación de prueba. Para efectos reversibles, establecer el ID y la regla al desinicializar el área de la hija.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Verifica los cambios**

Compruebe la condición después de la cancelación y el reinicio.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Replay el trazo original TestStore, cancelación por ID y conflicto de dos respuestas.

## Qué admite FFCrate

La dependencia de TCA anula y la observación macro debe ser igualada a Servicios e imágenes.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://github.com/pointfreeco/swift-composable-architecture)
