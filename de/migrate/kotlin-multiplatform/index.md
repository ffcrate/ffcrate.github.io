# Kotlin Multiplattform → FFCrate

Prüfe zuerst gemeinsame und plattformspezifische Source Sets. Portiere dann die gemeinsame UI und behalte die Plattformdienste bei.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Composable, expect/actual` | Node und Trait mit Implementierung |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | NavigationStack und Scope |
| `SQLDelight, Ktor, serialization` | ffcrate-db, HTTP-Port, DTO |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Shared UI und Platform Adapter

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

**Änderungen überprüfen**

Toggle the flag and keep the enclosing row identity unchanged.

### StateFlow und Snapshot

Eine Momentaufnahme der Quelle wird zur Eingabe der Szene. Speichern Sie den Anfangswert, die Konflation und die Startregeln, wenn die Benutzeroberfläche von ihnen abhängt.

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

**Änderungen überprüfen**

Aktualisieren Sie den Wert vor und unmittelbar nach der Montage und vergleichen Sie das endgültige Bild.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Module und regionale Referenzen

Setzen Sie eine gemeinsame Domäne in einer Rust-Bibliothek, Implementierungen in Hosts und eine Dienstbindung in einem Bereich sollte so lange wie ein Bildschirm oder eine Anwendung überleben.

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

**Änderungen überprüfen**

Ersetzen Sie eine Einrichtung und überprüfen Sie, ob sich der Bereich des angrenzenden Fensters nicht verändert hat.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Zerlegung und Status der Aufzeichnungen

Geben Sie jedem Datensatz einen eigenen Schlüssel, speichern Sie gespeicherte Werte und Ablenkung veralteter Ereignisse während der Zerstörung.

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

**Änderungen überprüfen**

Rückkehr von der verschachtelten Route und Neustart des Hosts mit dem wiederhergestellten Modell.

[Referenz zum Beispiel](/de/libraries/routing/)

### SQL und Transport

Speichern Sie das Schema und Protokoll. Verschieben Sie die SQL-Einstellungen und die HTTP-Fehleranzeige explizit. iOS und Android können verschiedene Transportadapter verwenden.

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

**Änderungen überprüfen**

Überprüfen Sie die API-Vertragstests und -werte nach der Transaktion.

19.513 GitHub · Compose Multiplatform Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/JetBrains/compose-multiplatform)

## Vergleich mit FFCrate

### Trennung von Common und Plattform

#### `Kotlin Multiplatform`

Kotlin Multiplatform hält gemeinsamen Code in commonMain und Plattform-Implementierungen in separaten Source-Sets.

[Projektdokumentation](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate trennt das Rust-Domänenmodell und Hosts durch Frachtpakete. One Scene wird in nativen und Web zusammengebaut, und Systemfunktionen bleiben in Adaptern.

[FFCrate-Dokumentation](/de/guides/project-structure/)

### Oberflächen der System-UI

#### `Kotlin Multiplatform`

Compose Multiplatform bietet eine gemeinsame deklarative Benutzeroberfläche und Integration mit dem Plattformcontainer.

[Projektdokumentation](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

Der FFCrate Embedded kann schrittweise an die gesteuerte Oberfläche angeschlossen werden, der Besitzer überträgt die Eingabe und die Rust-Szene behält die Identität der Elemente und des Modells bei.

[FFCrate-Dokumentation](/de/api/#ffcrate-brownfield)

## Ursprüngliches Verhalten erfassen

Löschen Sie die CommonMain/Ist-Matrix- und Plattformabhängigkeiten und finden Sie die Grenzen von Compose Multiplatform, Basis, Netzwerkclient und exportierbarem XCFramework.

## Ansicht portieren

Implementieren Sie eine gängige Rust-Szene, Verknüpfung mit mobilen, Desktop- und Web-Zielen, je nach Bedarf, Überprüfen Sie die Layout-Regeln im Browser-Layout separat komponieren.

## Daten und Host

Speichern Sie Ihre vorhandenen SQLDelight-Daten und URL. Lassen Sie Ihre KMP-Geschäftslogik hinter einer temporären nativen Schnittstelle oder migrieren Sie ein Modul mit den gleichen Vertragstests.

## Beide Versionen vergleichen

Führen Sie ein Beispiel auf zwei mobilen Hosts aus, prüfen Sie den Schema-/Transaktionsexport und die -stornierung sowie CORS und direkte Links im Web.

[Projektdokumentation](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## Bibliotheken und Werkzeuge

- [Multiplatform zusammensetzen](/de/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [Ktor Kunde](/de/migrate/kotlin-multiplatform/ktor/index.md)
- [Kotlin Coroutines / Flow](/de/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [Spule](/de/migrate/kotlin-multiplatform/coil/index.md)
- [Koin](/de/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/de/migrate/kotlin-multiplatform/sqldelight/index.md)
- [Zersetzung](/de/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX Paging](/de/migrate/kotlin-multiplatform/android-paging/index.md)
