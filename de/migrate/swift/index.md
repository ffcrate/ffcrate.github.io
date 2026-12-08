# Swift / SwiftUI → FFCrate

Übertrage Zustand und Bindings einer SwiftUI-Ansicht und binde Systemdienste über eigene Adapter an.

## Migration examples

- [Filter favorite places](/de/migrate/swift/favorite-places/index.md)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `View, body, ViewBuilder` | view!, Node, Argumente von Rust |
| `@State, @Binding, @Observable` | Umfang:: use_state, Aktionen und Fotos |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | Worklet, Effekt mit Reinigung, Ergebnis |
| `ForEach(id:), List, LazyVStack` | Stable Node Key, FlashList, VirtualRows |
| `NavigationPath, sheet, navigationDestination` | NavigationStack und Dialog / BottomSheet |
| `UIHostingController, NSHostingView, representable` | Embedded und eigener nativer Adapter |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db, SQL, Modell-Snapshot |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### SwiftUI View und ViewBuilder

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

**Änderungen überprüfen**

Toggle the flag and keep the enclosing row identity unchanged.

### Zustand, Bindung und Beobachtung

Geben Sie dem Poster den Snapshot und die Aktion der Aufzeichnung anstelle von Binding und das große Objekt, das durch einen externen Speicher beobachtet wird.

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

**Änderungen überprüfen**

Die beiden Bildschirme können ihren Filter unabhängig voneinander wechseln.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Umwelt und Abhängigkeit

Trennen Sie die Anzeigeeinstellungen von den Anwendungsdiensten, speichern Sie für verschachtelten Kontext die nächste Providerregel und einen Backup-Wert.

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

**Änderungen überprüfen**

Vergleichen Sie externe und interne Anbieter beim Wechsel der Schichten.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Aufgaben, Stornierungen und MainActor

Führen Sie einen Befehl mit einer Anmelde-ID aus. Hintergrundarbeit sendet eine eigene Nutzlast. Der Szenenhandler wendet nur das eigentliche Ereignis an.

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

Gehen Sie weg, bevor die Aufgabe endet, und öffnen Sie den Bildschirm mit anderen Eingaben erneut.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### ForEach, Liste und Identität

Leihen Sie sich eine Domänen-ID aus. Beschreiben Sie bei Swipe-Aktionen und -Gruppen das Verhalten und den Fokus separat.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Änderungen überprüfen**

Verschieben Sie die Zeilen, ändern Sie den dynamischen Typ und überprüfen Sie die Schriftrolle auf den ursprünglichen Eintrag.

[Referenz zum Beispiel](/de/components/flash-list/)

### NavigationStack und Präsentation

Abgleich der NavigationPath-Werte mit den Stapeldatensätzen, das Blatt mit dem Zustand der einzelnen Schichten; Verwendung überprüfbarer Parameter zur Dekodierung der Route.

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

Öffnen Sie die Aufzeichnung und das Blatt, schließen Sie sie in umgekehrter Reihenfolge, überprüfen Sie die Wiederherstellung des Entwurfs.

[Referenz zum Beispiel](/de/libraries/routing/)

### UIKit, AppKit und Host

Identifizieren Sie, wer für den Lebenszyklus, die Größe und die Zugänglichkeit verantwortlich ist, in Brownfield: Bearbeiten Sie Szenenbefehle in einem Container und geben Sie explizit Grenznachrichten ein.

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

**Änderungen überprüfen**

Überprüfen Sie das Einfügen, Fokussieren und Schließen des eingebauten Bildschirms beim Schließen des Fensters.

### SwiftData und Core Data

Exportieren Sie Geschäftswerte und explizite Link-IDs in einem versionierten Format.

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

Öffnen Sie eine Kopie der alten Beziehungsdaten und wiederholen Sie den Import.

70.664 GitHub · Swift Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/swiftlang/swift)

## Vergleich mit FFCrate

### Gemeinsame Schnittstelle für verschiedene OSes

#### `Swift / SwiftUI`

SwiftUI beschreibt deklarative Darstellungen und assoziiert sie mit einem beobachtbaren Modell auf Apple-Plattformen.

[Projektdokumentation](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

Mit FFCrate können Sie den Rust-Baum und das Modell auf Windows, Android und im Browser wiederverwenden, wodurch Apple-Systemaufrufe im Plattformadapter gespeichert werden.

[FFCrate-Dokumentation](/de/libraries/core/)

### Übergangsstatus

#### `Swift / SwiftUI`

SwiftUI bindet den Zustand an die Repräsentationsidentität und stellt einen eigenen Navigationsstack bereit.

[Projektdokumentation](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

In FFCrate ist der Status jedes Routenbesuchs ein separater Stapeldatensatz, und das Verschieben des Editors von GlobalId zwischen den Ebenen speichert eine Kopie davon.

[FFCrate-Dokumentation](/de/libraries/routing/)

## Ursprüngliches Verhalten erfassen

Markieren Sie Zustand, Bindung, Beobachtung, Umgebung, NavigationStack und SwiftData. Notieren Sie sich, wenn Task abgebrochen wird, welche Befehle MainActor erfordern und wie das Dokument gespeichert wird.

## Ansicht portieren

Beschreiben Sie den Node-Bildschirm und die Szenenereignisse. Bindend stellen Sie sich sowohl Daten als auch Aktionen vor. Legen Sie den Kontext oder Services::scope am Rand des verschachtelten Baums an. Halten Sie die UIKit / AppKit-Bindung am Oberflächenbesitzer.

## Daten und Host

Lassen Sie SwiftAPI mit Berechtigung und Delegierten in Xcode-Ziel, übergeben Sie Ihre FFI-Grenzwerte mit expliziten Kenntnissen.

## Beide Versionen vergleichen

Wenn auf iPhone und macOS Build auf beiden Systemen benötigt wird, überprüfen Sie VoiceOver, Dynamic Type, Tastatur, Deep Link und Stornierung, wenn Sie das Fenster schließen.

[Projektdokumentation](https://developer.apple.com/documentation/swiftui)

## Bibliotheken und Werkzeuge

- [Alamofeuer](/de/migrate/swift/alamofire/index.md)
- [SDWebImage](/de/migrate/swift/sdwebimage/index.md)
- [Königsfischer](/de/migrate/swift/kingfisher/index.md)
- [SnapKit](/de/migrate/swift/snapkit/index.md)
- [Die Composable Architektur](/de/migrate/swift/swift-tca/index.md)
- [Swift Package Manager](/de/migrate/swift/swift-package-manager/index.md)
- [AppKit](/de/migrate/swift/appkit/index.md)
- [AVFoundation](/de/migrate/swift/avfoundation/index.md)
- [Kombinat](/de/migrate/swift/combine/index.md)
- [Kerndaten](/de/migrate/swift/core-data/index.md)
- [Swift Concurrency](/de/migrate/swift/swift-concurrency/index.md)
- [Schnelle Beobachtung](/de/migrate/swift/swift-observation/index.md)
- [SwiftData](/de/migrate/swift/swiftdata/index.md)
- [UIKit](/de/migrate/swift/uikit/index.md)
