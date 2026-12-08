# Hooks

Halte Komponentenzustand in einer Szene, führe Effekte aus, lies Kontext und abonniere externe Stores.

Plattformen — macOS · Windows · Web.

`ComponentScene` und `Scope` identifizieren Zustand anhand von Fenster, Komponentenschlüssel und Slot-Namen. `use_memo` berechnet den Wert neu, wenn sich Abhängigkeiten ändern.

Effekte laufen nach dem Commit. Gib `use_sync_external_store` einen Server-Snapshot für SSR und eine Subscribe-Funktion für die eingebundene Komponente.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate --example counter
```

In der Geschichte von Hooks können Sie auch den Kontext, die zwingenden Links und die äußere Speicher überprüfen.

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

## Verwendung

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

## Hook-Referenz

Verwenden Sie zunächst die Kurzformen in `#[component]`. Binden Sie Werte und Aktionen auf oberster Ebene mit `let name = hook(...)`. Der Variablenname liefert den Schlüssel. Schreiben Sie `use_effect`, `use_imperative_handle` und `use_debug_value` als Anweisungen auf oberster Ebene. Jeder Effekt und jeder veröffentlichte imperative Zugriff erhält einen eigenen Slot an seiner Aufrufstelle. Verwenden Sie die benannten Methoden von `cx` in Hilfsfunktionen, für stabile Schlüssel in Schleifen und wenn ein Schlüssel eine Umbenennung überstehen oder von mehreren Aufrufern verwendet werden soll. Binden Sie die Wurzelkomponente mit `ComponentScene::new(1, component)` ein.

### Zustand und berechnete Werte

#### `use_state`

Speichert einen Wert für diese Komponenteninstanz, etwa einen Zähler oder einen Entwurf.

Geben Sie eine Initialisierung an und lesen Sie den Wert mit `get`. Verwenden Sie im Ereignishandler `update`, um den zuletzt gespeicherten Wert zu aktualisieren.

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

Behalten Sie beim Umbenennen einer Zustandsvariablen den vorhandenen Slot-Schlüssel bei.

```rust
let filter = cx.use_state("query", String::new);
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

Berechnet einen Wert für den aktuellen Renderdurchlauf, etwa die Warenkorbsumme.

Der Closure-Aufruf erfolgt bei jeder Auswertung der Komponente. Verwende ihn für reine Berechnungen ohne Cache.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

Verwendet ein aufwendiges Ergebnis wie eine gefilterte Liste erneut, solange die Eingaben gleich bleiben.

Geben Sie alle veränderlichen Eingaben als Abhängigkeiten an. Der Vergleich erfolgt mit `PartialEq`. Berücksichtigen Sie bei einer Suche die Anfrage und die Version der Datensätze.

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

Geben Sie jeder Berechnung einen eigenen Schlüssel, wenn eine Hilfsfunktion Vorschauen mehrerer Datensätze im selben Scope zwischenspeichert.

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### Effekte und Debugging

#### `use_effect`

Richtet beim Einhängen eine externe Subscription ein oder sendet einen Fensterbefehl.

Die Einrichtung läuft nach dem Commit und erneut bei geänderten Abhängigkeiten. Übergib `()` für einen Effekt pro Mount. Gib einen Cleanup-Closure zurück, der vor der erneuten Einrichtung und beim Aushängen das Abonnement beendet. Beim SSR entfällt die Einrichtung.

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

Geben Sie einem Effekt in einer Hilfsfunktion einen expliziten Schlüssel. Verwenden Sie bei wiederholten Aufrufen unterschiedliche Schlüssel, damit jede Einrichtung ihre eigene Bereinigung hat.

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

Zeigen Sie einen Wert wie den Verbindungsstatus im Komponenteninspektor an.

Geben Sie eine Closure an, die den Wert formatiert. Sie wird im Debug-Build aufgerufen.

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

Geben Sie eine Beschriftung an, wenn mehrere Debug-Werte im Inspektor unterscheidbar sein sollen.

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### Wert- und Elementreferenzen

#### `use_ref`

Speichert veränderliche Daten, die die Ansicht nicht darstellt, etwa ein Request-Token.

Dieselbe Komponenteninstanz und derselbe Slot liefern denselben `Rc<RefCell<T>>`. Eine Änderung über die Referenz löst kein Rendern aus. Gib den Borrow vor dem nächsten Ereignis frei.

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

Geben Sie jeder Zeile einen expliziten Schlüssel, wenn eine Hilfsfunktion pro Zeile eine Referenz speichert.

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

Setzt den Fokus oder markiert Text in einem Eingabefeld über ein anderes Steuerelement.

Binde die Referenz über das JSX-Prop `reference`. Sende den Befehl aus einem Handler oder einem Effekt nach dem Commit. Der Zielknoten muss die Aktion unterstützen und im selben Fenster eingehängt sein.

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

Verwenden Sie einen stabilen Eintragsschlüssel, wenn eine Schleife im selben Scope für jede Zeile ein Fokusziel anlegt.

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

Erstellt in der Elternkomponente eine typisierte Referenz auf die Befehle einer Kindkomponente.

Übergib die Referenz an die Kindkomponente. `current()` liefert `None`, bevor das Kind sein Handle bereitstellt und nachdem es ausgehängt wurde.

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

Benennen Sie die Referenzen, wenn eine Hilfsfunktion der Elternkomponente Zugriffe für mehrere Kindinstanzen im selben Scope erstellt.

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

Stellt einzelne Operationen einer Kindkomponente bereit, etwa das Fokussieren ihres Editors.

Das Kind erstellt das Handle nach dem Commit. Ändert sich eine Abhängigkeit, wird das Handle ersetzt. Beim Aushängen wird es entfernt.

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

Geben Sie einen expliziten Schlüssel an, wenn eine Hilfsfunktion den Zugriff ohne `#[component]` veröffentlicht.

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### Ereignisse

#### `on_press`

Verarbeiten Sie die Aktivierung einer Schaltfläche oder eines anderen anklickbaren Elements.

Übergeben Sie die zurückgegebene ID als `action` des Steuerelements. Bei der Verarbeitung erhält der Handler ein `HookEvent` mit Aktion, Modell und Host-Befehlen.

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

Behalten Sie den bekannten Aktionsschlüssel bei, wenn ein anderer Aufrufer damit auf diesen Handler zugreift.

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

Verarbeiten Sie eine bestimmte Ereignisart wie die Änderung eines Eingabefelds.

Übergeben Sie die zurückgegebene ID als `action` des Steuerelements. Der Handler läuft, wenn die ID und `ActionKind` übereinstimmen.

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

Verwenden Sie einen gemeinsamen expliziten Aktionsschlüssel, wenn ein Steuerelement verschiedene Ereignisarten an unterschiedliche Handler sendet.

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### Kontext, Dienste und Stores

#### `use_context`

Liest in einem Teilbaum einen gemeinsamen Wert, etwa die Bildschirmeinstellungen.

`Context<T>` definiert den Namen, den Typ und den Standardwert. Der nächstgelegene Provider liefert den Wert für seine Nachkommen.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

Setzt einen Kontextwert für einen Bildschirm oder einen kleineren Teilbaum.

Erzeuge die Kinder im Closure des Providers. Verwende beim Verteilen von Ereignissen dieselbe Verschachtelung, damit die Handler denselben Kontext sehen.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

Löst eine Abhängigkeit anhand ihres Typs auf, etwa die Datenquelle eines Bildschirms.

Die nächstgelegene Überschreibung hat Vorrang vor der Bindung der App. Behandle `MissingService` am Bildschirm, damit der Fehler sichtbar wird.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

Stellt eine lokale Implementierung bereit, etwa eine Testdatenquelle für einen Bildschirm.

Registriere die Überschreibung mit `Services::insert` und erzeuge die Kinder im Service-Scope. Die übrigen Bindungen kommen weiterhin aus dem übergeordneten Scope.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

Hält die Komponente mit einem Store synchron, der sich außerhalb der Szene ändern kann.

Übergib die Identität des Stores, ein kündbares Abonnement und Lesefunktionen für Client- und Server-Snapshot. Rufe nach einer Änderung `StoreSignal::notify` auf. Der erste Renderdurchlauf bei der Hydration verwendet den Server-Snapshot.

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

Geben Sie jedem Abonnement einer Hilfsfunktion einen Slot-Schlüssel. Verwenden Sie eine separate Store-Identität, um bei einem Quellenwechsel das Abonnement auszutauschen.

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### Fenstermesswerte

#### `use_safe_area`

Liest die verbleibenden Sicherheitsabstände, etwa den Bereich um die Aussparung eines Smartphones. Aktiviere das Feature `safe-area`.

Vor der ersten Messung kann der Wert `None` sein. Wende die verbleibenden Abstände einmal an. Die Bildschirmtastatur wird separat berücksichtigt.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

Wählt anhand der gemessenen Fenstergröße ein Layout, etwa eine kompakte Ansicht unter 700 px Breite.

Verwende `content()` für die Fläche der Szene und `window()` für das ganze Fenster. Das Feature `viewport` umfasst die APIs für Abmessungen und Ausrichtung.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

Liest die Ausrichtung der Oberfläche und die physische Lage des Geräts.

Eine Drehsperre kann `screen` im Hochformat halten, während `device` im Querformat liegt. Berücksichtige `None` vor der ersten Messung.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

Liest Fenstermaße, Ausrichtung und Sicherheitsabstände aus derselben Host-Messung.

Verwende den Snapshot, wenn sich das Layout beim Drehen nach mehreren Messwerten richtet. `snapshot.safe_area()` liest die Abstände aus derselben Revision.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### Hintergrundaufgaben

#### `use_worklet`

Bindet eine Komponente an ein beim Host registriertes Hintergrundprogramm.

Der Hook liefert einen Zugriff auf das Programm. Rufen Sie im Ereignishandler `spawn` zum Starten eines Workers und `run` zum Übergeben einer Aufgabe auf. Vor dem Ausführen des Beispiels: [Register the background program](/de/libraries/worklets/).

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

Geben Sie dem Thread einen aussagekräftigen Namen, um ihn in der Diagnose zu finden oder seine ID unabhängig vom Variablennamen zu halten.

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

Aktualisiert die Ansicht bei Fortschritt, Abschluss oder Fehler eines Workers.

Lies den Status aus `event.action.kind` und die Nutzdaten aus `event.action.value`. Behandle Abbruch und Fehler. Wenn Aufgaben parallel laufen können, füge eine Aufgaben-ID zu ihren Nachrichten hinzu.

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

[Signatur in Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## Beschränkungen

- Die Effekte erfordern einen Host, der commit verursacht. Bei der Server-Render HTML werden keine Nebenwirkungen ausgeführt.
