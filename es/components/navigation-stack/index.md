# NavigationStack

Abre una pantalla y recupera el estado de la anterior al volver.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/navigation-stack/) · [Ejemplo incorporado](/playground/embed/components/navigation-stack/)

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let back = on_press(|e| { NavigationStack::load(e.model, window, "report", "list").pop(e.model); });
    let pages = NavigationStack::load(cx.model(), window, "report", "list");
    pages.render(|screen| view! { <Column gap={10.0}>
        <Text text={screen.route()}/>
        <Button key={back} action={back} label="Back to" enabled={pages.can_pop()}/>
    </Column> })
}
```

## Ejemplo

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

## Métodos

- `load` ( `(&Model, window, name, root route)` ) — Carga una ventana separada.
- `push / replace` ( `(&mut Model and the route` ) — Crea una nueva instancia de la pantalla.
- `pop / pop_to_root` ( `&mut Model` ) — Devuelve las pantallas guardadas y elimina las grabaciones tomadas.
- `render` ( `fn(&Screen) → Node` ) — Crea un árbol de pantalla activo a través del circuito de transmisión.

### Estad de la visita

Abre los detalles, crea una segunda copia de los detalles y vuelve atrás. `Screen::key` otorga a los editores y escrílicos las claves separadas para cada visita, incluso si la ruta coincide.

### Operaciones con la estética

`push` añade una copia, `pop` devuelve la anterior con su estado, `replace` crea una nueva copia en la misma profundidad. `pop_to_root` elimina los registros superiores y sus valores. Para URL use Link y las rutas de archivo.

[Rust API](/api/rust/ffcrate/struct.NavigationStack.html)
