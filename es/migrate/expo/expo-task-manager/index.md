# Expo TaskManager / AntecedentesTask → FFCrate

Biblioteca · Cobertura parcial

3,134,578 npm · descargas expo-task-manager para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | Registro de folletos y hosts |
| `task payload, unregisterTaskAsync` | transacción |

## Porta la función

Establezca los tipos de tareas y inicie sesión al inicio del proceso. Utilice el sistema operativo para el trabajo periódico, para su descarga en suspensión - OS handoff ffcrate-transfer , para tareas de proceso - worklets.

### Registro y aplicación

Calculación dentro del registro de proceso bajo ID. Despertación periódica programa el sistema operativo de acuerdo a reglas limitadas, excepto para el adaptador de plataforma.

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

Distinguir entre pausa de proceso, cierre de pantalla y terminación de la aplicación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Datos diferidos y recuperación

Escriba la versión, ID y punto de control de la tarea antes de transferir al sistema operativo. Al reiniciar, restaurar sólo los registros actuales.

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

Reinicie durante la operación y asegúrese de que no hay doble grabación.

## Comprueba el resultado

Compruebe reinicio, cancelación, reinicio o reinicio, inicio de fondo y depuración en un dispositivo real.

## Qué admite FFCrate

La decisión de lanzamiento es tomada por el sistema operativo. No hay garantía universal de intervalo o operación después de la terminación forzada.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/background-task/)
