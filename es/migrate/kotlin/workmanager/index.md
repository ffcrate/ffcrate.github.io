# WorkManager → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Worker, WorkRequest, Constraints` | Planificador de acogida y Worklet para el proceso |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | ID, control y repetición sostenibles |

## Porta la función

Emphasize one-off/periodic, uniqueness and constraints. Link work to OS tasks, downloads to ffcrate-transfer, repeat without side effects to a permanent task ID.

### Ejecución y planificación

Deje la ejecución con las restricciones del sistema operativo en la plataforma soportada. Transfiera las tareas del proceso activo al programa explícitamente cancelado.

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

Compare el comportamiento cuando la red se desconecta y el proceso se detiene.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Tareas únicas y repetición

Anota la política KEEP/REPLACE y el estado intermedio. Para I/O, guarda el ID de operación cuando se repite.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Reinicie después del procesamiento parcial y comprobar la idempotencia.

## Comprueba el resultado

Verifique la red, las restricciones de la batería, el inicio retardado y la recuperación después de la muerte del proceso.

## Qué admite FFCrate

Cadenas y observables WorkInfo necesita un propietario de la aplicación y almacenamiento.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://developer.android.com/develop/background-work/background-tasks/persistent)
