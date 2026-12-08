# Dioxus → FFCrate

Porta un componente RSX a JSX en Rust. Revisa por separado señales, rutas y funciones de servidor.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### De RSX a JSX en Rust

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### Señales, efectos y solicitudes

Cambia `State` en el controlador mediante `HookEvent`. Inicia el trabajo en segundo plano desde el controlador o un efecto de montaje. Devuelve el resultado a la pantalla que lo solicitó.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Verifica los cambios**

Provoca varias actualizaciones rápidas. Sal de la pantalla durante una solicitud y comprueba que la respuesta no cambie otra pantalla.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Parámetros tipados y diseños de ruta

Conserva las rutas existentes. Busca la coincidencia con `recognize` y convierte los parámetros a tipos de Rust antes de elegir la pantalla. Reproduce los diseños anidados y conserva el estado de cada visita en la pila.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Verifica los cambios**

Abre una ruta con un ID válido y luego una ruta desconocida. Vuelve y comprueba el diseño anidado y el borrador.

### Funciones de servidor y SSR

Mantén el trabajo exclusivo del servidor detrás de una interfaz HTTP. Proporciona a la escena un servicio con implementaciones para renderizado de servidor, solicitudes del navegador y pruebas.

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

Compara una respuesta satisfactoria y un error de servidor en ambos clientes. Carga la página con Wasm desactivado para revisar el HTML inicial.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Ventanas de escritorio y renderizado nativo

Haz una lista de las pantallas que dependen del HTML o CSS de WebView. Reconstrúyelas con vistas de FFCrate. Configura la ventana nativa con `WindowSpec` y asigna los roles de accesibilidad en los nodos.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Verifica los cambios**

Prueba el cambio de tamaño, el foco y la escala de pantalla en macOS y Windows.

[Referencia del ejemplo](/es/libraries/desktop/)

40,016 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/DioxusLabs/dioxus)

## Comparación con FFCrate

### Rust markup

#### `Dioxus`

Dioxus usa RSX para árboles de componentes y señales para el estado reactivo. Sus herramientas full stack pueden exponer funciones Rust de servidor.

[Documentación del proyecto](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

FFCrate usa JSX en view! para construir valores Node. Usa Scene para definir vista y actualización, o ComponentScene para un componente funcional con hooks.

[Documentación de FFCrate](/es/libraries/macros/)

### Ventana nativa

#### `Dioxus`

Dioxus Desktop construye interfaz de escritorio a través de la renderización web en System WebView.

[Documentación del proyecto](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

FFCrate añade sus comandos nativos Canvas host, ventana y OS. El navegador DOM sigue siendo un host independiente del mismo árbol.

[Documentación de FFCrate](/es/libraries/desktop/)

## Anota el comportamiento original

Compare las señales variables, lectura-en-render, coroutine, APIs de documentos y funciones de servidor. Construya un mapa de llamadas de router Dioxus.

## Porta la vista

Reescribir el RSX para ver! o Nodo. Dar el estado a la escena o ganchos FFCrate , para una lista conectada asignar claves a los datos.

## Datos y anfitrión

Funciones de servidor separadas del cliente API . Deja un dominio Rust compartido. Configure el paquete para el host FFCrate real y compruebe los módulos del sistema.

## Compara las dos versiones

Verifique el anidamiento de archivos de rutas, el almacenamiento de enfoque después de mover el nodo, el primer marco de SSR y el número de llamadas remotas.

[Documentación del proyecto](https://dioxuslabs.com/learn/0.7/)

## Bibliotecas y herramientas

- [comandos de Tauri / WebView](/es/migrate/dioxus/tauri/index.md)
- [Playwright](/es/migrate/dioxus/playwright/index.md)
- [wgpu](/es/migrate/dioxus/wgpu/index.md)
- [Dioxus Fullstack](/es/migrate/dioxus/dioxus-fullstack/index.md)
- [Dioxus Router](/es/migrate/dioxus/dioxus-router/index.md)
