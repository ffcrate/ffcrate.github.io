# Hooks

Guarda estado de componentes, ejecuta efectos, lee el contexto y suscríbete a almacenes externos dentro de una escena.

Plataformas — macOS · Windows · Web.

`ComponentScene` y `Scope` identifican el estado por ventana, clave de componente y nombre del espacio. `use_memo` vuelve a calcular si cambian las dependencias.

Los efectos se ejecutan después de aplicar la vista. Pasa a `use_sync_external_store` una instantánea para SSR y una función de suscripción para el componente montado.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate --example counter
```

En la historia de Hooks también se puede comprobar el contexto, los enlaces imperativos y el almacenamiento externo.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! {
        <Column gap={10.0}>
            <Text text={status}/>
            <Button key={add} action={add} label="Add 40 items"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! { <Button key={add} action={add} label={status}/> }
}
```

## Referencia de hooks

Empieza con las formas breves dentro de `#[component]`. Vincula los valores y las acciones con `let name = hook(...)` en el nivel superior. La variable aporta la clave. Escribe `use_effect`, `use_imperative_handle` y `use_debug_value` como sentencias de nivel superior. Cada efecto y cada interfaz imperativa tiene su propia ranura en el punto de llamada. Usa los métodos con nombre de `cx` en funciones auxiliares, para claves estables en bucles y cuando una clave deba sobrevivir a un cambio de nombre o compartirse entre llamadas. Monta el componente raíz con `ComponentScene::new(1, component)`.

### Estado y valores calculados

#### `use_state`

Guarda un valor para esta instancia del componente, como un contador o un borrador.

Proporciona un inicializador y lee el valor con `get`. En un evento, usa `update` para actualizar el último valor guardado.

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

Conserva la clave de la ranura al cambiar el nombre de una variable que ya guarda estado.

```rust
let filter = cx.use_state("query", String::new);
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

Calcula un valor para el renderizado actual, como el total del carrito.

El cierre se ejecuta en cada evaluación del componente. Úsalo para cálculos puros que no requieran caché.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

Reutiliza un resultado costoso, como una lista filtrada, mientras sus entradas permanezcan iguales.

Pasa cada entrada variable como dependencia. Las dependencias se comparan con `PartialEq`. En búsquedas, incluye la consulta y una versión de los registros.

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

Da una clave a cada cálculo cuando una función auxiliar almacene vistas previas de varios registros en un mismo ámbito.

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### Efectos y depuración

#### `use_effect`

Crea una suscripción externa o envía un comando a la ventana al montar el componente.

La función de inicio se ejecuta tras aplicar el árbol y vuelve a ejecutarse cuando cambian las dependencias. Pasa `()` para asociarla al montaje. Devuelve un cierre de limpieza para cancelar la suscripción antes de repetir la operación y al desmontar el componente. SSR omite la inicialización.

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

Especifica una clave para un efecto en una función auxiliar. Usa claves distintas si se repite la llamada para que cada configuración tenga su propia limpieza.

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

Muestra un valor, como el estado de conexión, en el inspector de componentes.

Pasa una clausura que dé formato al valor. La clausura se ejecuta en las compilaciones de depuración.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn filter(cx: &mut Scope<'_>) -> Node {
    let active = use_state(|| false);
    let toggle = on_press(|event| {
        active.update(event, |previous| !previous);
    });
    let status = if *active.get() { "Open only" } else { "All" };
    use_debug_value(|| status.to_owned());
    view! { <Button action={toggle} label={status} /> }
}
```

Añade una etiqueta cuando necesites distinguir varios valores de depuración en el inspector.

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### Referencias a valores y elementos

#### `use_ref`

Guarda datos mutables que la vista no muestra, como un token de solicitud.

La misma instancia y el mismo espacio devuelven el mismo `Rc<RefCell<T>>`. Escribir mediante la referencia no programa un renderizado. Libera el préstamo antes del siguiente evento.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn submit(cx: &mut Scope<'_>) -> Node {
    let attempts = use_ref(|| 0_u32);
    let action = on_press(|_| {
        let previous = *attempts.borrow();
        *attempts.borrow_mut() = previous.saturating_add(1);
    });
    view! { <Button action={action} label="Submit" /> }
}
```

Da una clave explícita a cada fila cuando una función auxiliar guarde una referencia por fila.

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

Enfoca un campo o selecciona parte de su texto desde otro control.

Asocia la referencia con la propiedad JSX `reference`. Envía el comando desde un controlador o un efecto después de aplicar el árbol. El nodo debe estar montado en la misma ventana y admitir la acción.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

Usa una clave de elemento estable cuando un bucle cree un destino de enfoque para cada fila del mismo ámbito.

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

Crea en el componente padre una referencia tipada a los comandos que expone el hijo.

Pasa la referencia al componente hijo. `current()` devuelve `None` antes de que el hijo publique el manejador y después de desmontarlo.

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

Nombra las referencias cuando una función auxiliar del padre cree interfaces para varias instancias hijas en el mismo ámbito.

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

Expone operaciones concretas del componente hijo, como enfocar su editor.

El hijo crea el manejador tras aplicar el árbol. Si cambia una dependencia, sustituye el manejador anterior. Al desmontar el componente se limpia la referencia.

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

Da una clave explícita a la publicación cuando crees la interfaz en una función auxiliar sin `#[component]`.

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### Eventos

#### `on_press`

Gestiona la activación de un botón u otro control pulsable.

Pasa el ID devuelto como `action` del control. Al procesar el evento, el manejador recibe un `HookEvent` con la acción, el modelo y los comandos del host.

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

Conserva la clave de acción cuando otra llamada ya la utilice para llegar a este manejador.

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

Gestiona un tipo de evento, como los cambios en un campo de entrada.

Pasa el ID devuelto como `action` del control. El manejador se ejecuta cuando coinciden el ID y `ActionKind`.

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

Usa la misma clave explícita cuando un control envíe distintos tipos de evento a distintos manejadores.

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### Contexto, servicios y almacenes

#### `use_context`

Lee un valor compartido en un subárbol, como la configuración de una pantalla.

`Context<T>` define el nombre, el tipo y el valor predeterminado. El proveedor más cercano suministra el valor a sus descendientes.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

Define un valor de contexto para una pantalla o un subárbol menor.

Construye los hijos dentro del cierre del proveedor. Conserva la misma estructura al distribuir eventos para que los controladores vean el mismo contexto.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

Obtén una dependencia por tipo, como la fuente de datos de una pantalla.

La sustitución más cercana tiene prioridad sobre el servicio de la aplicación. Gestiona `MissingService` en la pantalla para informar del problema.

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

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

Proporciona una implementación local, como una fuente de datos simulada para probar una pantalla.

Registra la sustitución con `Services::insert` y construye los descendientes dentro del ámbito del servicio. El resto de los servicios se resuelve en el ámbito padre.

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

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

Mantén el componente sincronizado con un almacén que puede cambiar fuera de la escena.

Pasa la identidad del almacén, una suscripción cancelable y las funciones de lectura de las instantáneas de cliente y servidor. Llama a `StoreSignal::notify` tras escribir. La hidratación usa la instantánea del servidor en el primer renderizado.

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

Asigna una clave de ranura a cada suscripción de una función auxiliar. Usa una identidad del almacén independiente para renovar la suscripción al cambiar de origen.

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### Medidas de la ventana

#### `use_safe_area`

Lee los márgenes de área segura restantes, como el espacio reservado alrededor de la muesca de un móvil. Activa la característica `safe-area`.

Antes de la primera medición, el valor puede ser `None`. Aplica una vez los márgenes restantes. El host mide por separado el espacio que cubre el teclado.

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

Elige un diseño según las dimensiones de la ventana, como una disposición compacta por debajo de 700 px.

Usa `content()` para el área disponible para la escena y `window()` para la ventana completa. La característica `viewport` incluye las API de dimensiones y orientación.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

Lee la orientación de la interfaz y la posición física del dispositivo.

El bloqueo de giro puede mantener `screen` en vertical mientras `device` está en horizontal. Ten en cuenta `None` antes de la primera medición.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn orientation_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = cx.use_orientation().map_or_else(
        || "Orientation unavailable".into(),
        |value| format!("Screen {:?}", value.screen),
    );
    ffcrate::view! { <Text text={status} /> }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

Lee las dimensiones de la ventana, la orientación y los márgenes seguros de una misma medición.

Usa la instantánea si el diseño depende de varios valores al girar. `snapshot.safe_area()` lee los márgenes de la misma revisión.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### Tareas en segundo plano

#### `use_worklet`

Vincula el componente con un programa de fondo registrado en el host.

El hook devuelve un identificador del programa. Desde un manejador de eventos, llama a `spawn` para crear un hilo y a `run` para enviarle una tarea. Antes de ejecutar el ejemplo, [Register the background program](/es/libraries/worklets/).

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

Da al hilo un nombre descriptivo para identificarlo en el diagnóstico o conservar su ID aunque cambie el nombre de la variable.

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

Actualiza la vista cuando un trabajador informa del progreso, la finalización o un error.

Lee el estado en `event.action.kind` y los datos en `event.action.value`. Gestiona la cancelación y los errores. Si varias tareas pueden coincidir, incluye su identificador en los mensajes.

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

[Firma en Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## Limitaciones

- Los efectos requieren un anfitrión que provoca el commit. Cuando se rendirá el servidor HTML los efectos secundarios no se inician.
