# Hilos y tareas

Ejecuta tareas en workers de fondo con nombre y devuelve progreso, resultados o cancelación a la escena.

Plataformas — macOS · Windows · Web.

Registra un programa en el entorno y arráncalo desde un controlador. La escena recibe el progreso o el resultado como acción.

El entorno de escritorio ejecuta el trabajo en hilos nativos. El Storybook web ejecuta Wasm en un Web Worker. DevTools muestra los bucles registrados.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En Thread load, empiece dos flujos. Desactivar los elementos de UI mientras el progreso entra en la escena.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### Desde el escenario

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) Enlaces la secuencia llamada a la instancia de componente.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) Envía comandos de inicio, cancelación y de parada.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) - El protocolo de comando entre el escenario y el host.
- [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) Processes acoge eventos en el contexto de un componente.

### Host y tareas de fondo

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) - Registra el procesador con el ID del programa.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) Transmite el progreso y proporciona una señal de cancelación.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) Ajusta el trabajo de fondo periódico del anfitrión.

## Limitaciones

- El procesador debe verificar el señal de cancelación y terminar entre las porciones. Historia web lanza sus programas en Web Workers.
