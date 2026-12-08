# Swift / SwiftUI → FFCrate

Porta el estado y los enlaces de una pantalla SwiftUI. Conecta los servicios del sistema mediante adaptadores.

## Migration examples

- [Filter favorite places](/es/migrate/swift/favorite-places/index.md)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `View, body, ViewBuilder` | vista!, Nodo, Rust 's argumentos |
| `@State, @Binding, @Observable` | Ámbito:: use_state , acciones y fotos |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | Worklet, efecto con limpieza, resultado |
| `ForEach(id:), List, LazyVStack` | Llave de nodo estable, FlashList, VirtualRows |
| `NavigationPath, sheet, navigationDestination` | NavigationStack y Dialog/BottomSheet |
| `UIHostingController, NSHostingView, representable` | Embedded y su propio adaptador nativo |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db , SQL, instantánea del modelo |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### SwiftUI View and ViewBuilder

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```swift
import SwiftUI

struct OrderRow: View {
    let title: String
    let urgent: Bool

    var body: some View {
        HStack {
            Text(title)
            if urgent { Text("Urgent") }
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

### State, Binding and Observation

Haga explícito al propietario del valor variable. Dar al póster la instantánea y la acción de la grabación en lugar de Binding, y el objeto grande observado a través de una tienda externa.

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

Las dos pantallas pueden cambiar su filtro de forma independiente.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Medio ambiente y dependencia

Separar los ajustes de visualización de los servicios de aplicación. Para el contexto anidado, ahorre la regla del proveedor más cercana y un valor de copia de seguridad.

`context.rs`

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

**Verifica los cambios**

Compare proveedores externos e internos al cambiar los turnos.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Tareas, cancelaciones y Héctor Principal

Haga un comando con un ID de inicio de sesión. El trabajo de fondo envía una carga útil de propiedad. El manejador de escena aplica sólo el evento real.

`worklets.rs`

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

**Verifica los cambios**

Camine antes de que la tarea termine y vuelva a abrir la pantalla con otras entradas.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Para cada uno, lista e identidad

Borrow a domain ID. Para las acciones y grupos de intercambio, describa el comportamiento y se centre por separado.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Verifica los cambios**

Mover las líneas, cambiar el tipo dinámico y comprobar el desplazamiento a la entrada original.

[Referencia del ejemplo](/es/components/flash-list/)

### NavigationStack y presentación

Coincide con los valores de NavigationPath a los registros de la pila, la hoja al estado de capa individual. Utilice parámetros verificables para decodificar la ruta.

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

Abra el registro y la hoja, cierre en orden inverso, compruebe la recuperación del proyecto.

[Referencia del ejemplo](/es/libraries/routing/)

### UIKit, AppKit y Host

Identificar quién es responsable del ciclo de vida, tamaño y accesibilidad. En brownfield, maneje comandos de escena en un contenedor y escriba explícitamente mensajes fronterizos.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Verifica los cambios**

Compruebe la inserción, el enfoque y el cierre de la pantalla incorporada al cerrar la ventana.

### Datos básicos y datos de SwiftData

Exportar valores de negocio e identificar enlaces explícitos a través de un formato versionado. Para un nuevo esquema, verifique la migración en las transacciones.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**Verifica los cambios**

Abra una copia de los datos de relación antiguos y repita la importación.

70,664 GitHub · estrellas de segunda mano a 2026-12-04. [Fuente del indicador](https://github.com/swiftlang/swift)

## Comparación con FFCrate

### Interfaz común para diferentes OSs

#### `Swift / SwiftUI`

SwiftUI describe las representaciones declarativas y las asocia con un modelo observable en las plataformas de Apple.

[Documentación del proyecto](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

FFCrate le permite reutilizar el árbol y el modelo Rust en Windows, Android y en el navegador, guardando las llamadas del sistema de Apple en el adaptador de plataforma.

[Documentación de FFCrate](/es/libraries/core/)

### Estado de transición

#### `Swift / SwiftUI`

SwiftUI une el estado a la identidad de representación y proporciona su propia pila de navegación.

[Documentación del proyecto](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

En FFCrate , el estado de cada visita de ruta es un registro de pila separado, y mover el editor de GlobalId entre capas guarda una copia de ella.

[Documentación de FFCrate](/es/libraries/routing/)

## Anota el comportamiento original

Marca Estado, Binding, Observation, Environment, NavigationStack y SwiftData. Anota cuando se cancela la tarea, que los comandos requieren MainActor, y cómo se almacena el documento.

## Porta la vista

Describir la pantalla de Nodo y los eventos de Escena. Imagínese tanto datos como acción. Ponga contexto o Services::scope en el borde del árbol anidado. Mantenga la unión UIKit/AppKit en el propietario de la superficie.

## Datos y anfitrión

Deje SwiftAPI con derecho y delegue en Xcode-target, pasar a través de sus valores fronterizos FFI con competencia explícita. Compruebe la disponibilidad de API de acuerdo con la versión OS.

## Compara las dos versiones

En iPhone y macOS , si se necesita construir en ambos sistemas, comprobar VoiceOver, Dinámica Tipo, teclado, enlace profundo y cancelación cuando se cierra la ventana.

[Documentación del proyecto](https://developer.apple.com/documentation/swiftui)

## Bibliotecas y herramientas

- [Alamofire](/es/migrate/swift/alamofire/index.md)
- [SDWebImage](/es/migrate/swift/sdwebimage/index.md)
- [Kingfisher](/es/migrate/swift/kingfisher/index.md)
- [SnapKit](/es/migrate/swift/snapkit/index.md)
- [La Arquitectura Composable](/es/migrate/swift/swift-tca/index.md)
- [Swift Package Manager](/es/migrate/swift/swift-package-manager/index.md)
- [AppKit](/es/migrate/swift/appkit/index.md)
- [AVFoundation](/es/migrate/swift/avfoundation/index.md)
- [Combinación](/es/migrate/swift/combine/index.md)
- [Datos básicos](/es/migrate/swift/core-data/index.md)
- [Swift Concurrency](/es/migrate/swift/swift-concurrency/index.md)
- [Observación de contrafuegos](/es/migrate/swift/swift-observation/index.md)
- [SwiftData](/es/migrate/swift/swiftdata/index.md)
- [UIKit](/es/migrate/swift/uikit/index.md)
