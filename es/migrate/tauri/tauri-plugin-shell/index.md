# Tauri Shell / sidecars → FFCrate

Biblioteca · Necesita un adaptador

828,634 npm · @tauri-apps/plugin-shell descargas para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Command.create, shell permissions` | de verificación de la carga de pagos y de la lista de destinatarios |
| `Child, stdout events, kill` | Trabajador de mensajes limitados y parar |

## Porta la función

Inventa comandos y el sidecar del ciclo de vida. Seleccione los folletos para las tareas de aplicación, deje un proceso separado con el host con el protocolo tipod permitlist.

### Comandos y parámetros verificables

Permitir que las operaciones se administren tipos y argumentos explícitos. Dejar la ejecución del sidecar al adaptador de aplicación nativo.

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

Envía un método desconocido y un valor del tipo incorrecto.

### Retirada de flujo, cancelación y tiempo de vida

Vincular el proceso a la operación y al propietario. Limitar separadamente el tamaño de la salida y el método de terminación cuando cierra la ventana.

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

Cierre la ventana durante un proceso activo y compruebe sin actualización tardía.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Verifique el cierre del sidecar, el tiempo de salida, el reinicio y el rechazo de argumentos inesperados.

## Qué admite FFCrate

No hay ningún plugin común API comandos y la entrega de sidecar compatible con Tauri en el FFCrate .

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://v2.tauri.app/plugin/shell/)
