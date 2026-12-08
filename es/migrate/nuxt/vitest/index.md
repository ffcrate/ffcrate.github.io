# Vitest → FFCrate

Herramienta · Necesita un adaptador

17,633 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vitest-dev/vitest)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `test, expect, vi.mock` | Pruebas de carga, rasgo y aplicación de pruebas |
| `jsdom, fake timers, render` | FFCrate Testkit y Tiempo de Escena |

## Porta la función

Pruebas de comportamiento transfer a pruebas de unidad Rust y pruebas de escena con ffcrate-testkit. Guardar la fijación, el reloj controlado y la secuencia original del orden de las acciones.

### Pruebas y dependencias limpias

Reescribir las pruebas de reglas de negocio en Rust. Sustituir la fuente externa para el rasgo obvio, salvando las entradas y respuestas originales.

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

Los mismos accesorios deben producir los mismos resultados y errores.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### DOM, temporizadores y efectos de la UI

Para la interfaz de usuario, escenas separadas de la red. Las partes del navegador siguen compruebando E2E y la escena Rust corren con tiempo controlado.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Verifica los cambios**

Compare el tapping, la transición y la espera sin demoras manuales.

## Comprueba el resultado

Compare los resultados de la prueba en ambas versiones y compruebe la imagen en el mismo tamaño y conjunto de fuentes.

## Qué admite FFCrate

Los temporizadores falsos y las API de mock JS están siendo reemplazados por servicios Rust falsos. El navegador E2E se está eliminando por separado.

[Documentación de FFCrate](/es/api/#ffcrate-testkit) · [Fuente primaria](https://vitest.dev/guide/)
