# Reacto de los trabajos nativos → FFCrate

Biblioteca · Cobertura parcial

14,081,926 npm · descargas de folletos reaccionarios para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | Programa registrado y folleto de trabajo |
| `scheduleOnRN, runtime lifecycle` | on_worklet and ID operations |

## Porta la función

Reescribir el cuerpo de trabajo a una función determinista con datos de propiedad de flujo. Pase los mensajes copiados y defina por separado la cancelación, cierre y evento de terminación.

### Características, mano de obra y carga útil

Reescribir el cálculo como una función sobre los valores transferidos. El identificador del programa se especifica en el registro del host.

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

Ejecute de dos copias y compruebe que los eventos corresponden a la clave deseada.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Conclusión, progreso y cancelación

Progreso/success/failed/cancelled. Una vez que la pantalla está cerrada, rechazar las respuestas de identificación de lanzamiento tardío.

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

Crear una segunda carrera y entregar el primer resultado último.

## Comprueba el resultado

Cancelar la larga tarea, cerrar la pantalla antes de la respuesta, y comprobar que la próxima ejecución utiliza un nuevo identificador.

## Qué admite FFCrate

El conjunto de secuencias y los valores compartidos dependen del host.El código JS y los objetos capturados no son importados.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://docs.swmansion.com/react-native-worklets/)
