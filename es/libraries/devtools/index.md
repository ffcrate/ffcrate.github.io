# DevTools

Inspecciona el árbol montado, edita los valores de hooks compatibles y mide renderizados, memoria y frecuencia de callbacks por hilo.

Plataformas — macOS · Windows · Web.

En una compilación de depuración, selecciona un nodo montado para ver sus hooks y editar los valores compatibles. El perfilador registra la evaluación de componentes y los cambios del árbol.

Cada gráfico de hilo cuenta callbacks de pantalla o del bucle de eventos completados por segundo. La memoria y las vistas tienen contadores separados.

## Inicio rápido

Debug-profil · de la raíz repositorio

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

Abre Counter y pulsa Inspect. Selecciona CounterView en Components y registra el siguiente cambio en Profiler.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### La conexión y el árbol

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) - Conecta el inspector al host de depuración.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) - Fotos del árbol, estado y cálculos.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) Nombre y valor para la copia seleccionada.

### Flujos y mediciones

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) - Registra el flujo controlado por la aplicación.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) - Recoge la retroalimentación del ciclo de flujo.
- [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) recoge la frecuencia de ejecución de callback.

## Limitaciones

- El panel web mide el flujo principal de requestAnimationFrame y los trabajadores web registrados. En el host nativo, los flujos propios son visibles después de la grabación de la probe.
