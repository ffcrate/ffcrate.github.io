# flutter_test / integration_test → FFCrate

Herramienta · Recubrimiento parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate Harness, Tick, Tap y Semántica |
| `integration_test, golden, Semantics` | Storybook , Testkit y Real Hosts |

## Porta la función

Recoger la escena y la semántica en Testkit, determinar el tiempo de Tick explícito y las pruebas de estado/ruto. Superficies del sistema, teclado y notificaciones comprobar en simuladores o dispositivos.

### Bombas y toques

Cree una escena con un dispositivo y un tiempo fijo. Busque el elemento por el nombre y el papel y transmita la acción al huésped de prueba habitual.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Verifica los cambios**

Después de presionar, el texto disponible del botón debe cambiar.

[Referencia del ejemplo](/es/components/button/)

### Navegación, imágenes y semántica

Realice un escenario en sin cabeza, luego confirme el enfoque nativo y de vuelta en el dispositivo. Para marcos de oro, captura tamaños y tema.

`routing.rs`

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

**Verifica los cambios**

Compruebe la vuelta al borrador y leer por el lector de pantalla.

[Referencia del ejemplo](/es/libraries/routing/)

## Comprueba el resultado

Juega a la prueba a través de tap/input/scroll y compara imágenes con los mismos tamaños, fuentes y plataforma.

## Qué admite FFCrate

Golden Flutter no coincide con ningún otro renderizador. Necesitas un parámetro FFCrate.

[Documentación de FFCrate](/es/api/#ffcrate-testkit) · [Fuente primaria](https://docs.flutter.dev/testing)
