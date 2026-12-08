# Navegación y enlaces profundos

Resuelve rutas basadas en archivos, conserva el estado al volver y abre la aplicación mediante un enlace profundo.

Plataformas — macOS · Windows · Web.

`NavigationStack` conserva por entrada el borrador, el foco y la posición de desplazamiento. Atrás vuelve a la entrada anterior y a su estado.

En escritorio, registra un esquema URL para que el sistema abra enlaces profundos en la aplicación. En el navegador, el enrutador resuelve ruta y parámetros y gestiona el historial.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En el archivo de layouts, introduzca la carpeta, girar las revistas y cambiar entre Summary y Details.

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Usage

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### Rutas de archivos

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) - Rutas de formularios en la etapa de montaje.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) Encuentra la ruta y sus parámetros dinámicos.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) - Inserta la página en la ranura anidada.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) - Transmite la acción a los manipuladores de la cáscara activa.

### Los estados y las transiciones

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html) Almacena una secuencia de casos de pantallas en el modelo.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) - Enlaces el rendimiento a la grabación de la pila actual.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) Quita la llave del nodo de la identidad de una pantalla en particular.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) - Análisis del enlace y verificación del registro de la solicitud.

## Limitaciones

- Para volver de su navegador a la aplicación nativa, registre su esquema URL en el paquete de operaciones.
