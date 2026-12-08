# Reagieren → FFCrate

Portiere einen JSX-Bildschirm und prüfe Zustand und Navigation mit denselben Tests.

## Migration examples

- [Build a searchable product list](/de/migrate/react/product-filter/index.md)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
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

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Props und Kinder von Komponenten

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

**Änderungen überprüfen**

Toggle the flag and keep the enclosing row identity unchanged.

### Von CSS zu Ansichten und Klassen

Setze Flex oder Grid an der Ansicht. Übertrage bedingte Stile in Props oder Utility-Klassen. Formuliere benötigte Selektorregeln explizit.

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

**Änderungen überprüfen**

Verkleinere das Fenster. Prüfe den Textumbruch und das Aussehen fokussierter und deaktivierter Steuerelemente.

[Referenz zum Beispiel](/de/libraries/layout/)

### Zustand aktualisieren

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

**Änderungen überprüfen**

Press twice quickly and verify Count 2.

### Aktionen und Reducer

Ordne Ereignisse typisierten Aktionen zu. Lege den Zustandsübergang in `Scene::update` ab oder rufe dort einen reinen Reducer auf.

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

**Änderungen überprüfen**

Spiele Add, Reset und eine fremde Aktion jeweils mit demselben Anfangszustand ab.

### Abgeleitete Werte und Memoisierung

Berechne einfache abgeleitete Werte beim Aufbau des Knotens. Cache aufwendige Berechnungen mit `use_memo` und übergib alle veränderlichen Eingaben als Abhängigkeiten.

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

**Änderungen überprüfen**

Ändere die Datensätze bei gleichem Suchbegriff. Die gefilterte Liste soll die neuen Daten anzeigen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Effekte und Cleanup

Starte klickgesteuerte Requests im Ereignishandler. Richte Abonnements in `use_effect` ein und gib einen Cleanup-Closure zurück. Miss das Layout mit einer Host-API.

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

**Änderungen überprüfen**

Öffne, schließe und öffne den Editor erneut. Der Fokus soll nach dem Einhängen gesetzt werden, ohne doppelte Abonnements. SSR soll keinen Fokusbefehl senden.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Referenzen und Befehle für Kindkomponenten

Verwende `use_ref` für einen veränderlichen Wert und `ElementRef` für ein eingehängtes Feld. Stelle die Operationen des Kindes über `ImperativeRef` bereit.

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

**Änderungen überprüfen**

Rufe den Fokusbefehl vor und nach dem Einhängen auf. Entferne das Kind und prüfe, ob sein Handle geleert wird.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Kontext und externe Stores

Verwende `Context<T>` für einen Wert, den Nachkommen gemeinsam nutzen. Übergib für einen veränderlichen externen Store ein Abonnement, einen Cleanup und Snapshots für Client und Server.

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

Ändere den Store außerhalb der Komponente. Die Komponente soll den neuen Wert zeigen und ihren lokalen Zustand behalten.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Bedingte Kinder und Listenschlüssel

Erzeuge optionale Knoten und Listen in Rust. Verwende die Datensatz-ID als Schlüssel für die Zeile und ihren Komponenten-Scope. Nutze `GlobalId`, um eingehängten Inhalt im selben Fenster zwischen Eltern zu verschieben.

**Änderungen überprüfen**

Ordne die Zeilen neu. Entwurf und Fokus sollen beim zugehörigen Datensatz bleiben.

### Kontrollierte Felder und Validierung

Speichere die Eingabe als Entwurf. Parse den Wert separat und prüfe ihn vor dem Speichern. Lass die Prüfung im Submit-Handler, auch wenn ungültige Eingaben den Button deaktivieren.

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

**Änderungen überprüfen**

Probiere ein leeres Feld, null, einen Buchstaben und 18. Gespeichert werden soll nur 18.

### URLs, Layouts und Verlauf

Behalte öffentliche URLs und parse ihre Parameter beim Routenabgleich. Erzeuge die Routentabelle aus Dateien. Speichere den Entwurf pro Besuch im zugehörigen Stack-Eintrag und prüfe den Zugriff vor dem Öffnen.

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

**Änderungen überprüfen**

Öffne `/orders/1042/` direkt. Prüfe bei `/orders/bad/` die Anzeige für eine ungültige ID. Geh zurück und prüfe, ob der Entwurf erhalten ist.

### Laden, Fehler und SSR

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

**Änderungen überprüfen**

Teste eine verzögerte Antwort, einen Erfolg und einen Fehler. Vergleiche das anfängliche Server-HTML mit der Oberfläche nach der Hydration.

### Portale und Dialoge

Lege die Ebene und das Ziel für den Fokus nach dem Schließen fest. Behalte dieselbe `GlobalId`, wenn der Editor im selben Fenster zwischen Zeile und Dialog wechselt.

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

**Änderungen überprüfen**

Tippe in den Editor, verschiebe ihn in den Dialog und schließe den Dialog. Prüfe Entwurf und Fokus.

[Referenz zum Beispiel](/de/libraries/layers/)

252.721 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/react/react)

## Vergleich mit FFCrate

### Komponenten und Zielplattformen

#### `React`

React beschreibt Komponenten in JavaScript und TypeScript. React DOM verbindet den Baum mit dem Browser.

[Projektdokumentation](https://react.dev/learn)

#### FFCrate

Macros view! sammelt Node von Rust-Komponenten. General Scene kann in einem Browser oder einem nativen Fenster geöffnet werden, wobei Statustypen und Aktionen gespeichert werden.

[FFCrate-Dokumentation](/de/libraries/core/)

### Zustand und Effekte

#### `React`

React speichert den lokalen Zustand der Hooks, und Effekte binden sich an Commit und Unmount.

[Projektdokumentation](https://react.dev/reference/react/useEffect)

#### FFCrate

ComponentScene unterstützt state and effects.Scene ermöglicht es Ihnen, das gleiche Verhalten durch Update, Ansicht und Modell für deterministische Tests explizit auszudrücken.

[FFCrate-Dokumentation](/de/libraries/hooks/)

### HTML und Offline

#### `React`

React DOM kann das initiale HTML auf dem Server rendern und React im Browser über hydrateRoot daran anbinden.

[Projektdokumentation](https://react.dev/reference/react-dom/server)

#### FFCrate

FFCrate erzeugt HTML aus der Rust-Szene und verbindet es mit einer Wasm-Sitzung. Der Storybook-Export nutzt einen Service Worker, um öffentliche Seiten offline zu öffnen.

[FFCrate-Dokumentation](/de/guides/web/)

## Ursprüngliches Verhalten erfassen

Nehmen Sie eine URL mit Download, Formular und Backup. Sperren Sie HTML vor der Hydrierung, Abfrageoptionen, Formularwerte bei Rückgaben und Unmount-Anfragen.

## Ansicht portieren

Konvertieren Sie JSX-Komponenten in Funktionen, die Ansicht verwenden!. Separate Ereignisbehandlung und Rendering mit Scene::update und Scene::view. Verwenden Sie ComponentScene und Hooks mit stabilen Tasten für den lokalen Zustand.

## Daten und Host

Übertragen Sie die Reduzibles zusammen mit den Testdaten auf Rust. Für DOM-Integrationen, Token und Cache lassen Sie klare Grenzen. Eine Route kann auf der Ebene eines bestehenden Servers umgeschaltet werden.

## Beide Versionen vergleichen

Vergleichen Sie direkte URL, Zurück, Tab-Fokus, Formularfehler, Abfrageabbruch und Hydratation mit derselben Eingabe.

[Beispiel für die Migration einer React-Ansicht](/de/guides/migrate-react/)

[Projektdokumentation](https://react.dev/learn/add-react-to-an-existing-project)

## Bibliotheken und Werkzeuge

- [shadcn/ui](/de/migrate/react/shadcn/index.md)
- [Axios](/de/migrate/react/axios/index.md)
- [Playwright](/de/migrate/react/playwright/index.md)
- [Material UI](/de/migrate/react/mui/index.md)
- [Tailwind CSS](/de/migrate/react/tailwind/index.md)
- [Storybook](/de/migrate/react/storybook/index.md)
- [Zustand](/de/migrate/react/zustand/index.md)
- [Reaktionsrouter](/de/migrate/react/react-router/index.md)
- [TanStack Query](/de/migrate/react/tanstack-query/index.md)
- [Reaktionshakenform](/de/migrate/react/react-hook-form/index.md)
- [Zod](/de/migrate/react/zod/index.md)
- [Bewegung](/de/migrate/react/motion/index.md)
- [GSAP](/de/migrate/react/gsap/index.md)
- [Tanstack Tisch](/de/migrate/react/tanstack-table/index.md)
- [Apollo-Kunden](/de/migrate/react/apollo-client/index.md)
- [Radix-Primitiven](/de/migrate/react/radix/index.md)
- [React Testing Bibliothek](/de/migrate/react/react-testing-library/index.md)
- [Redux Toolkit / RTK Query](/de/migrate/react/redux-toolkit/index.md)
- [TanStack Virtual](/de/migrate/react/tanstack-virtual/index.md)
