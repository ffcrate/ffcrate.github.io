# Kotlin / Android → FFCrate

Portiere einen Compose-Bildschirm, erhalte die Zustandsverantwortung und prüfe Android-Zurück und IME.

## Migration examples

- [Count glasses of water](/de/migrate/kotlin/water-counter/index.md)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Ansicht, Node-Teams, virtuelle Liste |
| `rememberSaveable, StateFlow, ViewModel` | use_state und externes Bild |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect, Worklet, Stornierung |
| `NavController, SavedStateHandle, Intent` | NavigationStack, DeepLinks, Aufzeichnungsmodell |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db und typisierte SQL |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Composable und Modifier

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.key

data class Order(val id: Long, val title: String)

@Composable
fun Orders(orders: List<Order>) {
    Column { orders.forEach { order -> key(order.id) { Text(order.title) } } }
}
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Änderungen überprüfen**

Reorder two records with the same title and check that their identities stay distinct.

### Remember und ViewModel

Setzen Sie einen temporären Entwurf in Scope, erholen Sie die Daten, die durch die Erholung Aktivität von einer externen Quelle gehen.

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

Drehen Sie den Bildschirm und stellen Sie die Aktivität getrennt von der Routenänderung wieder her.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### LaunchedEffect und Coroutines

Trennen Sie das Ergebnis der Operation vom Lebenszyklus des Hosts, lassen Sie die Start-ID und die Fortschrittsnachricht zu dem bestimmten Bereich gehören.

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

**Änderungen überprüfen**

Gehen Sie vom Bildschirm weg und stellen Sie sicher, dass das späte Ergebnis das neue nicht ersetzt.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### NavHost, Intent und Back

Verschieben Sie die Einstellungen und den gespeicherten Zustand des Datensatzes. Android Intent direkt zum eingegebenen Parsing des Links und der aktuellen Szene.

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

Check Back mit Tastatur, normaler Ausgabe und Kaltstart.

[Referenz zum Beispiel](/de/libraries/routing/)

### Genehmigungen und Lebenszyklus

Manifest- und Host-Betrieb in einem Lösungsszenario zusammenfassen, Deaktivierte/Denied/Nicht unterstützte und Anwendungsrückgabeverarbeitung angeben.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Änderungen überprüfen**

Wenn Sie die Berechtigung beim ersten Start ablehnen, schalten Sie sie dann durch die Einstellungen ein.

### Raum und gespeicherte Versionen

Nehmen Sie das alte Schema hochladen und verschieben Sie die DAO-Abfragen mit Parametern.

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

Überprüfen Sie, ob Sie die Produktionskopie mit der vorherigen Version aktualisieren möchten.

23.598 GitHub · Jetpack Proben bei 2026-12-04 komponieren. [Indikatorquelle](https://github.com/android/compose-samples)

## Vergleich mit FFCrate

### Abmessungen, Bauteile und Zustand

#### `Kotlin / Android`

Jetpack Compose verwendet Composables-, Modifier- und Android-Anwendungsstatusdaten.

[Projektdokumentation](https://developer.android.com/compose)

#### FFCrate

FFCrate sammelt View und Node über Rust-Funktionen und wendet sie auf das Gesamtmodell für Android, iOS, Desktop und Web an.

[FFCrate-Dokumentation](/de/libraries/layout/)

### Systemische Herausforderungen

#### `Kotlin / Android`

AndroidX WorkManager behandelt verzögerte Arbeit mit Systembeschränkungen.

[Projektdokumentation](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate trennt die Arbeit des Prozesses von den geplanten Aufgaben des Betriebssystems. Die Szene kann Ergebnisse durch getippte Nachrichten empfangen, wobei das Fenster vom Aufgabenmanager getrennt bleibt.

[FFCrate-Dokumentation](/de/libraries/worklets/)

## Ursprüngliches Verhalten erfassen

Wählen Sie Aktivität/Fragment mit Status- und Raumdatei. Klicken Sie auf Stapel zurück, gespeichertInstanceState, Fenstereinsätze und WorkManager Aktionen.

## Ansicht portieren

Ersetzen Sie Composable oder XML mit Node und Hooks, rememberSaveable mit einem klaren Snapshot, NavHost mit NavigationStack und einer getippten Route. Android Activity hinterlässt Lebenszyklus, Back und Berechtigungen.

## Daten und Host

Flow, Room und WorkManager führen unabhängige Schritte durch getippte Ereignisse, SQLite- und OS-Aufgaben durch. Berechtigungen und Intent-Filter werden neben der Android-Bindung gespeichert.

## Beide Versionen vergleichen

Überprüfen Sie Ecken, Kaltstart durch Absicht, IME, Prozess Tod, einen Hintergrundjob bekommen, und TalkBack auf Android .

[Projektdokumentation](https://developer.android.com/compose)

## Bibliotheken und Werkzeuge

- [Nachrüstung/OkHttp](/de/migrate/kotlin/retrofit/index.md)
- [Dolch/Hilf](/de/migrate/kotlin/hilt/index.md)
- [Ktor Kunde](/de/migrate/kotlin/ktor/index.md)
- [Kotlin Coroutines / Flow](/de/migrate/kotlin/kotlin-flow/index.md)
- [Spule](/de/migrate/kotlin/coil/index.md)
- [AndroidX Media3](/de/migrate/kotlin/media3/index.md)
- [AndroidX Navigation](/de/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX Paging](/de/migrate/kotlin/android-paging/index.md)
- [Jetpack-Komponierung](/de/migrate/kotlin/jetpack-compose/index.md)
- [Zimmer](/de/migrate/kotlin/room/index.md)
- [WorkManager](/de/migrate/kotlin/workmanager/index.md)
