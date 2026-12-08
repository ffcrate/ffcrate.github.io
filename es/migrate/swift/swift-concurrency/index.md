# Swift Concurrency → FFCrate

APIs y estándares Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Task, TaskGroup, @MainActor` | equipo y folleto de trabajo |
| `AsyncStream, withTaskCancellationHandler` | Generación de señalización y operación |

## Porta la función

Aislamiento del actor coincidente y cancelación estructurada con los propietarios de tareas Rust. instantáneas de propiedad de pase. UI mutando porciones hacia adelante a través de eventos de host.

### Tarea, PrincipalActor y cancelación

Separar el cálculo y la aplicación del resultado. En la tarea, transferir los datos de propiedad deseados, leer los resultados en el área de la interfaz de usuario.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

Cancelar el grupo cuando te vayas y abras una nueva copia.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Resultados de AsyncSequence y Final

Organizar el flujo de imágenes y la regla de terminación. Hacer la cancelación del transporte separado del filtrado de eventos tardíos.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Verifica los cambios**

Después de la cancelación, la respuesta no cambia el estado de la otra pantalla.

## Comprueba el resultado

Compruebe la cancelación al cerrar el padre, las solicitudes simultáneas y sin actualizaciones de fondo de la escena destruida.

## Qué admite FFCrate

Actores y TaskGroup Swift no se ejecutan en Rust. La semántica de cada tarea se define por el límite.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
