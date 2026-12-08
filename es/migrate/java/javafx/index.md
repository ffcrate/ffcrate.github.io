# JavaFX / OpenJFX → FFCrate

UI-tulkit · Recubrimiento parcial

3,315 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/openjdk/jfx)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | Worklet, Action and Progress |

## Porta la función

Convierta un controlador FXML en Escena, propiedades/bindings en valores y eventos computables, ObservableList en filas clave. Seleccione JavaFX CSS y transiciones de escena.

### FXML, unión y control

Extraiga el estado del controlador FXML. Las propiedades obligatorias y el contenido del niño se transmiten a la función de la pantalla.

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

Compruebe el modo sin un elemento infantil y la versión completada.

### UI Flow and Asynchronous Task

El cálculo está fuera del escenario. El progreso y el resultado se aplican al procesador de la interfaz de usuario, la cancelación pertenece a la instancia de la operación.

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

Compruebe la entrada durante la cirugía severa y el cierre de la ventana.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe el propietario de enfoque original, cálculo de tamaño, Estrado modal, y orden del evento de edición.

## Qué admite FFCrate

FXML bootloader y el gráfico de escena JavaFX no están incluidos en FFCrate.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://openjfx.io/openjfx-docs/)
