# Riverpod → FFCrate

Biblioteca · Cobertura parcial

7,437 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/rrousselGit/riverpod)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | Servicios, use_service , suscripción |
| `FutureProvider.family, AsyncValue, autoDispose` | Recursos obtenidos Resultado titular, ID clave y cancelación |

## Porta la función

Mueva a los proveedores para escribir Servicios y repositorios. AsyncValue Guardar como estados enum, familia como mapa por parámetros, autoDisponer como el propietario cerrando la tarea en limpieza.

### Proveedor, alcance y anulación

Transfiera las fábricas de servicio a la raíz y zonas anidadas. read/watch distinguir por la necesidad de actualizar la vista.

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

Reemplazar el API en una zona y ver el estado del vecino.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### AsyncValue, familias y autoDispose

Mover carga/data/error como estados separados. El parámetro cambiante crea una nueva clave de consulta; configurar la limpieza al desmontar.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Verifica los cambios**

Leave during Future y accede a otra instancia con un nuevo entorno.

## Comprueba el resultado

Revise la anulación en la prueba, cancelación en el cuidado, instantáneas de dos ajustes y el proveedor de actualización a la vuelta.

## Qué admite FFCrate

El gráfico del proveedor y la cogeneración Riverpod no se construyen automáticamente.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://riverpod.dev/docs/introduction/getting_started)
