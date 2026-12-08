# Svelte / SvelteKit → FFCrate

Porta el estado y los valores derivados de Svelte. Después comprueba la ruta, el formulario y la carga de SvelteKit.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | Node::children, descendiente de fábrica |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | file_routes!, SSR, APIs del servidor |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Estado reactiva y derivado

Pass the same box count to both views. The text is derived from that input.

```svelte
<script lang="ts">
  let { boxes }: { boxes: number } = $props();
  let pieces = $derived(boxes * 12);
</script>
<p>{pieces} pieces</p>
```

`pieces.rs`

```rust
fn pieces(boxes: u32) -> ffcrate::Node {
    ffcrate::view! { <Text text={format!("{} pieces", boxes * 12)}/> }
}
```

**Verifica los cambios**

Pass 6 and then 7 boxes. Check for 72 pieces and 84 pieces.

### Términos, llave cada uno y snippets

Describir las ramas de un Rust regular y guardar la clave de cada elemento. Snippet como una función cuando el niño necesita ser construido más adelante.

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

Inserte y reorganice la fila, compruebe su texto actual y su clave.

### bind:valor y eventos

Sustitúyase la comunicación bidireccional con el valor del modelo y el manipulador de cambio. Los cambios de pariente deben dar lugar al mismo texto que la entrada del usuario.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Verifica los cambios**

Compruebe la actualización del campo después de que el programa se restablezca.

### Tiendas y contextos

Describir el formulario y el ciclo de suscripción. Use Context para el área lexical, tienda externa para la fuente general.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Verifica los cambios**

Dos consumidores ven una revisión, el consumidor remoto deja de recibir actualizaciones.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Carga, acciones y enrutamiento

Mover las rutas de archivos y los estatus HTTP. Las acciones de formulario salen del procesador del servidor y proporcionan al cliente un resultado y un contrato de error.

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

Compruebe la entrada directa, el formulario de vuelta y repetición después de 422.

### Transitions and Local Animations

Disuelva la transición de la apariencia, el movimiento entre las poses y reorganizar la lista. Guardar el modo de movimiento reducido y la duración manejable.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compare el rápido desarrollo, el reverso y el orden de los elementos.

[Referencia del ejemplo](/es/libraries/animation/)

90,200 GitHub · Estrellas de terciopelo a 2026-12-04. [Fuente del indicador](https://github.com/sveltejs/svelte)

## Comparación con FFCrate

### Reactividad local

#### `Svelte / SvelteKit`

Svelte utiliza runas para efectos de estado, computación y componente.

[Documentación del proyecto](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate ofrece Rust -hooks con tipos y modo Escena con una actualización clara. Los mismos eventos se pueden realizar en Testkit y en la ventana del sistema.

[Documentación de FFCrate](/es/libraries/hooks/)

### Salida del servidor

#### `Svelte / SvelteKit`

SvelteKit enlaza el diseño, los datos de la página y las rutas para SSR.

[Documentación del proyecto](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate utiliza una escena Rust común para HTML, DOM/ Wasm y aplicaciones nativas. La exportación web estática incluye lanzamiento sin conexión.

[Documentación de FFCrate](/es/guides/web/)

## Anota el comportamiento original

Identificar props, snippets y encuadernaciones, $state/$derived/$effect, carga y acciones de página. Medir el formulario cuando se envía con y sin JS.

## Porta la vista

Compare $state al modelo o use_state , derivado a use_memo , efecto a use_effect después de la confirmación. Las ranuras son entradas de nodo, las transiciones son Moción.

## Datos y anfitrión

Leave +page.server and form actions on the old server. Transfer typed data to SSR and router. Restore native form semantics and redirect policy.

## Compara las dos versiones

Verifique el formulario de presentación doble, el error de esquiamiento, el enfoque/cerrar y las relaciones HTML antes de la hidratación.

[Documentación del proyecto](https://svelte.dev/docs/kit/introduction)

## Bibliotecas y herramientas

- [Playwright](/es/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/es/migrate/svelte/tailwind/index.md)
- [Vite](/es/migrate/svelte/vite/index.md)
- [GSAP](/es/migrate/svelte/gsap/index.md)
- [SvelteKit](/es/migrate/svelte/sveltekit/index.md)
- [Vitesta](/es/migrate/svelte/vitest/index.md)
- [svelte-i18n](/es/migrate/svelte/svelte-i18n/index.md)
