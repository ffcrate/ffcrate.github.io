# Kotlin Multiplatform → FFCrate

Revisa los conjuntos de código común y de plataforma antes de portar la interfaz compartida y conservar los servicios específicos.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Composable, expect/actual` | Nodo y rasgo con la aplicación |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | NavigationStack and Scope |
| `SQLDelight, Ktor, serialization` | ffcrate-db , puerto HTTP, DTO |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Adaptadores UI compartidos y plataforma

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun OrderRow(title: String, urgent: Boolean) {
    Row {
        Text(title)
        if (urgent) Text("Urgent")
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

### StateFlow y snapshot

Una instantánea de la fuente se convierte en la entrada de la escena. Guardar el valor inicial, la conflación y comenzar reglas si la interfaz de usuario depende de ellos.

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

Actualizar el valor antes e inmediatamente después de montar y comparar la imagen final.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Módulos y referencias regionales

Ponga un dominio común en una biblioteca Rust, implementaciones en anfitriones y un enlace de servicio en un área debe sobrevivir siempre y cuando una pantalla o una aplicación.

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

Sustituir un servicio de fijación y comprobar que el área de la ventana adyacente no ha cambiado.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Decompose and Status of Records

Dar a cada registro su propia clave, registrar los valores almacenados y la deflexión de los eventos anticuados durante la destrucción.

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

Regresar de la ruta anidada, luego reiniciar el host con el modelo restaurado.

[Referencia del ejemplo](/es/libraries/routing/)

### SQL y transporte

Guardar el esquema y el protocolo. Mover la configuración SQL y la pantalla de error HTTP explícitamente. iOS y Android pueden utilizar diferentes adaptadores de transporte.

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

Compruebe los valores y pruebas de contrato API después de la transacción.

19,513 GitHub · Compose estrellas multiplataforma a 2026-12-04. [Fuente del indicador](https://github.com/JetBrains/compose-multiplatform)

## Comparación con FFCrate

### Separación de plataformas y comunes

#### `Kotlin Multiplatform`

Kotlin Multiplatform mantiene el código común en las implementaciones de plataformas comunesMain y en conjuntos de fuentes separadas.

[Documentación del proyecto](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate separa el modelo de dominio Rust y alberga paquetes de Cargo. Una escena se monta en nativo y Web, y las funciones del sistema permanecen en los adaptadores.

[Documentación de FFCrate](/es/guides/project-structure/)

### Superficies de la interfaz de usuario del sistema

#### `Kotlin Multiplatform`

Compose Multiplatform proporciona una interfaz de usuario declarativa común e integración con su contenedor de plataforma.

[Documentación del proyecto](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

El FFCrate Embedded se puede conectar gradualmente a la superficie controlada, el propietario transmite la entrada, y la escena Rust conserva la identidad de los elementos y el modelo.

[Documentación de FFCrate](/es/api/#ffcrate-brownfield)

## Anota el comportamiento original

Eliminar las dependencias comunesMain/actuales de matriz y plataforma. Encontrar los límites de Compose Multiplatform, base, cliente de red, y XCFramework exportable.

## Porta la vista

Implementar una escena Rust común. Enlace a los objetivos móviles, de escritorio y web según sea necesario. Compruebe Comprobar reglas de diseño por separado en el diseño del navegador.

## Datos y anfitrión

Guarda tus datos y URL existentes SQLDelight. Deja tu lógica de negocio KMP detrás de una interfaz nativa temporal, o migra un módulo con las mismas pruebas de contrato.

## Compara las dos versiones

Ejecute una muestra en dos anfitriones móviles, compruebe la exportación y cancelación del esquema/transacción, y compruebe CORS y enlaces directos en la web.

[Documentación del proyecto](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## Bibliotecas y herramientas

- [Multiplataforma](/es/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [Ktor Client](/es/migrate/kotlin-multiplatform/ktor/index.md)
- [Kotlin Coroutines / Flujo](/es/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [Coil](/es/migrate/kotlin-multiplatform/coil/index.md)
- [Koin](/es/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/es/migrate/kotlin-multiplatform/sqldelight/index.md)
- [Decompose](/es/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX Paging](/es/migrate/kotlin-multiplatform/android-paging/index.md)
