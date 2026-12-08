# React → FFCrate

Porta una pantalla JSX y comprueba su estado y navegación con las mismas pruebas.

## Migration examples

- [Build a searchable product list](/es/migrate/react/product-filter/index.md)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `JSX, props, children` | `view!, Node` |
| `className, CSS, flex, grid` | `View, classes!, ColorRole` |
| `useState, setState` | `Scope::use_state, State::update` |
| `useReducer, dispatch` | `Scene::update` |
| `useMemo, selectors` | `use_derived, use_memo` |
| `useEffect, useLayoutEffect` | `Scope::use_effect, WindowCommand` |
| `useRef, forwardRef, useImperativeHandle` | `use_ref, ElementRef, ImperativeRef` |
| `createContext, useSyncExternalStore` | `Context<T>, StoreSignal` |
| `map, key` | `Node::children, Scope::child, GlobalId` |
| `value, onChange, onSubmit` | `Field, ActionKind::Change` |
| `React Router, Outlet, navigate` | `file_routes!, recognize, NavigationStack` |
| `Suspense, lazy, Error Boundary` | `Suspense in view!, Resource, Result` |
| `createPortal, Dialog` | `Portal, Layer, Dialog, GlobalId` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Propiedades e hijos de un componente

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```tsx
export function OrderRow({ title, urgent }: { title: string; urgent: boolean }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
      <span>{title}</span>
      {urgent && <span>Urgent</span>}
    </div>
  );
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

### De CSS a vistas y clases

Configura flex o grid en la vista. Pasa los estilos condicionales a las propiedades o clases utilitarias. Expresa de forma explícita los efectos de los selectores que use la pantalla.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Verifica los cambios**

Estrecha la ventana. Comprueba el salto de línea y el aspecto de los controles enfocados y deshabilitados.

[Referencia del ejemplo](/es/libraries/layout/)

### Actualizar el estado

Start at zero and render the count in the button. Update from the latest count on each press.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(n => n + 1)}>Count {count}</button>;
}
```

`click_count.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count + 1));
    view! { <Button action={add} label={format!("Count {}", count.get())}/> }
}
```

**Verifica los cambios**

Press twice quickly and verify Count 2.

### Acciones y reductores

Asocia los eventos con acciones tipadas. Aplica la transición en `Scene::update` o llama desde allí a un reductor puro.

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

Prueba Add, Reset y una acción no relacionada a partir del mismo estado inicial.

### Valores derivados y memorización

Calcula los valores derivados sencillos al construir el nodo. Guarda en caché los cálculos costosos con `use_memo` e incluye todas las entradas variables en las dependencias.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Verifica los cambios**

Cambia los registros sin cambiar la búsqueda. La lista filtrada debe reflejar los datos nuevos.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Efectos y limpieza

Envía las solicitudes activadas por un clic desde el controlador. Configura las suscripciones en `use_effect` y devuelve una función de limpieza. Mide el diseño con la API del host.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Verifica los cambios**

Abre, cierra y vuelve a abrir el editor. Debe recibir el foco al montarse y no dejar suscripciones duplicadas. SSR no debe enviar un comando de foco.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Referencias y comandos del componente hijo

Usa `use_ref` para un valor mutable y `ElementRef` para un campo montado. Expón las operaciones del hijo mediante `ImperativeRef`.

`imperative.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

**Verifica los cambios**

Llama al comando de foco antes y después de montar el hijo. Retíralo y comprueba que la referencia se borre.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Contexto y almacenes externos

Usa `Context<T>` para un valor compartido por los descendientes. Para un almacén externo que cambie, proporciona suscripción, limpieza e instantáneas de cliente y servidor.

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

Cambia el almacén desde fuera del componente. El componente debe mostrar el valor nuevo y conservar su estado local.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Hijos condicionales y claves de lista

Construye en Rust los nodos opcionales y las listas. Usa el ID del registro para la fila y el ámbito del componente. Usa `GlobalId` para mover contenido montado entre padres de la misma ventana.

**Verifica los cambios**

Reordena las filas. El borrador y el foco deben seguir al registro al que pertenecen.

### Campos controlados y validación

Guarda el texto escrito como borrador. Analiza el valor por separado y valídalo antes de guardar. Mantén la validación en el controlador de envío, aunque el botón se desactive si hay errores.

```tsx
import { useState } from "react";

export function Amount() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState(0);
  const amount = Number(draft);
  const valid = /^\+?\d+$/.test(draft.trim()) && amount > 0 && amount <= 4_294_967_295;
  return (
    <form onSubmit={event => {
      event.preventDefault();
      if (valid) setSaved(amount);
    }}>
      <label>Quantity <input value={draft} onChange={event => setDraft(event.target.value)} /></label>
      {!valid && <p>Enter a positive integer</p>}
      <button disabled={!valid}>Save</button>
      <p>Saved {saved}</p>
    </form>
  );
}
```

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

Prueba el campo vacío, cero, una letra y 18. Solo debe guardarse 18.

### URL, diseños e historial

Conserva las URL públicas y analiza los parámetros al buscar la ruta. Genera la tabla de rutas a partir de archivos. Guarda cada borrador en su entrada de la pila y comprueba el acceso antes de abrir la pantalla.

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

Abre `/orders/1042/` directamente. Prueba `/orders/bad/` y comprueba la pantalla de ID no válido. Vuelve y confirma que se conserva el borrador anterior.

### Carga, errores y SSR

Put the loading view in the Suspense fallback and read the resource in its child. Render request errors from the result. Handle lazy code loading separately from data loading.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Verifica los cambios**

Prueba una respuesta lenta, un éxito y un error. Compara el HTML inicial del servidor con la interfaz después de la hidratación.

### Portales y diálogos

Define la capa y adónde vuelve el foco al cerrarla. Mantén el mismo `GlobalId` si el editor se mueve entre una fila y un diálogo en la misma ventana.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Verifica los cambios**

Escribe en el editor, muévelo al diálogo y ciérralo. Comprueba el borrador y el foco.

[Referencia del ejemplo](/es/libraries/layers/)

252,721 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/react/react)

## Comparación con FFCrate

### Componentes y plataformas de objetivos

#### `React`

Reactúa describe componentes en JavaScript y TypeScript. Reactar DOM vincula el árbol al navegador.

[Documentación del proyecto](https://react.dev/learn)

#### FFCrate

Macros view! recoge Nodo de componentes Rust. Escena general se puede abrir en un navegador o una ventana nativa, salvando tipos de estado y acciones.

[Documentación de FFCrate](/es/libraries/core/)

### Estado y efectos

#### `React`

React almacena el estado local de ganchos, y los efectos se unen para comprometerse y desmontar.

[Documentación del proyecto](https://react.dev/reference/react/useEffect)

#### FFCrate

ComponentScene apoya el estado y los efectos.La escena permite expresar explícitamente el mismo comportamiento mediante la actualización, la vista y el modelo para pruebas deterministas.

[Documentación de FFCrate](/es/libraries/hooks/)

### HTML y offline

#### `React`

React DOM puede renderizar el HTML inicial en el servidor y conectar React en el navegador con hydrateRoot.

[Documentación del proyecto](https://react.dev/reference/react-dom/server)

#### FFCrate

FFCrate genera el HTML a partir de la escena Rust y lo conecta con una sesión Wasm. La exportación de Storybook usa un service worker para reabrir páginas públicas sin conexión.

[Documentación de FFCrate](/es/guides/web/)

## Anota el comportamiento original

Tome una URL con descarga, formulario y copia de seguridad. Bloquee HTML antes de la hidratación, opciones de consulta, forma valores en las devoluciones y solicitudes insuperables.

## Porta la vista

Convertir componentes JSX en funciones que utilizan la vista!. Manejo y renderizado de eventos separados con Scene::update y Scene::view . Use ComponentScene y ganchos con claves estables para el estado local.

## Datos y anfitrión

Transfiera los reducibles a Rust junto con los datos de prueba. Para las integraciones DOM, fichas y caché, deje límites claros. Una ruta se puede cambiar al nivel de un servidor existente.

## Compara las dos versiones

Compare la URL directa, la espalda, el enfoque de pestañas, error de formulario, cancelación de consultas e hidratación a la misma entrada.

[Ejemplo de migración de una pantalla React](/es/guides/migrate-react/)

[Documentación del proyecto](https://react.dev/learn/add-react-to-an-existing-project)

## Bibliotecas y herramientas

- [shadcn/ui](/es/migrate/react/shadcn/index.md)
- [Axios](/es/migrate/react/axios/index.md)
- [Playwright](/es/migrate/react/playwright/index.md)
- [Material UI](/es/migrate/react/mui/index.md)
- [Tailwind CSS](/es/migrate/react/tailwind/index.md)
- [Storybook](/es/migrate/react/storybook/index.md)
- [Zustand](/es/migrate/react/zustand/index.md)
- [React Router](/es/migrate/react/react-router/index.md)
- [TanStack Query](/es/migrate/react/tanstack-query/index.md)
- [React Hook Form](/es/migrate/react/react-hook-form/index.md)
- [Zod](/es/migrate/react/zod/index.md)
- [Motion](/es/migrate/react/motion/index.md)
- [GSAP](/es/migrate/react/gsap/index.md)
- [TanStack Table](/es/migrate/react/tanstack-table/index.md)
- [Apollo Client](/es/migrate/react/apollo-client/index.md)
- [Radix Primitives](/es/migrate/react/radix/index.md)
- [Biblioteca de Pruebas de Reacción](/es/migrate/react/react-testing-library/index.md)
- [Redux Toolkit / RTK Query](/es/migrate/react/redux-toolkit/index.md)
- [TanStack Virtual](/es/migrate/react/tanstack-virtual/index.md)
