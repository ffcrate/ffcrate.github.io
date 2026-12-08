# Svelte / SvelteKit → FFCrate

Übertrage Svelte-Zustand und abgeleitete Werte und prüfe Route, Formular und Laden aus SvelteKit.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | view!, Node::children , Fabrikabkömmling |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | file_routes!, SSR, Server APIs |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Reaktivzustand und abgeleitet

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

**Änderungen überprüfen**

Pass 6 and then 7 boxes. Check for 72 pieces and 84 pieces.

### Begriffe, Keyed Each und Snippets

Beschreiben Sie die Zweige eines regulären Rust und speichern Sie den Schlüssel jedes Elements.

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

Legen Sie die Zeile ein und ordnen Sie sie neu an, überprüfen Sie den aktuellen Text und Schlüssel.

### bind:value und Events

Ersetzen Sie die Zwei-Wege-Kommunikation durch den Wert aus dem Modell und dem Change-Handler.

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

Überprüfen Sie die Feldaktualisierung nach dem Zurücksetzen des Programms.

### Stores und Kontexte

Verwenden Sie Kontext für den lexikalischen Bereich, externen Speicher für die allgemeine Quelle.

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

Zwei Verbraucher sehen eine Revision, der Fernverbraucher erhält keine Updates mehr.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Last, Aktionen und Routing

Dateirouten und HTTP-Status verschieben. Formularaktionen verlassen den Serverprozessor und geben dem Client einen Ergebnis- und Fehlervertrag.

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

Überprüfen Sie die direkte Eingabe, zurück und wiederholen Sie das Formular nach 422.

### Übergänge und lokale Animationen

Lösen Sie den Übergang des Aussehens, Bewegung zwischen Posen und ordnen Sie die Liste neu an. Speichern Sie den Modus der reduzierten Bewegung und der überschaubaren Dauer.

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

**Änderungen überprüfen**

Vergleichen Sie die schnelle Entfaltung, Umkehrung und Reihenfolge der Elemente.

[Referenz zum Beispiel](/de/libraries/animation/)

90.200 GitHub · Svelte Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/sveltejs/svelte)

## Vergleich mit FFCrate

### Lokale Reaktivität

#### `Svelte / SvelteKit`

Svelte verwendet Runen für Zustands-, Berechnungs- und Komponenteneffekte.

[Projektdokumentation](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate bietet Rust-Haken mit Typen und Szenenmodus mit einem klaren Update. Die gleichen Ereignisse können im Testkit und im Systemfenster durchgeführt werden.

[FFCrate-Dokumentation](/de/libraries/hooks/)

### Serverausgang

#### `Svelte / SvelteKit`

SvelteKit verknüpft Layout, Seitendaten und Routen für SSR.

[Projektdokumentation](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate verwendet eine gängige Rust-Szene für HTML, DOM/Wasm und native Anwendungen. Statischer Webexport beinhaltet den Offline-Start.

[FFCrate-Dokumentation](/de/guides/web/)

## Ursprüngliches Verhalten erfassen

Identifizieren Sie Requisiten, Snippets und Bindungen, $state/$derived/$effect, Load und Page Actions. Messen Sie das Formular beim Einreichen mit und ohne JS.

## Ansicht portieren

Vergleichen Sie $state mit Modell oder use_state, abgeleitet zu use_memo, Effekt zu use_effect nach Commit. Slots sind Node-Eingänge, Übergänge sind Motion.

## Daten und Host

+page.server und Formularaktionen auf dem alten Server hinterlassen. getippte Daten an SSR und Router übertragen. native Formularsemantik wiederherstellen und Richtlinien umleiten.

## Beide Versionen vergleichen

Überprüfen Sie die doppelte Einreichung von Formularen, Fehlerüberspringen, Fokus / Schließen und HTML-Verhältnisse vor der Hydratation.

[Projektdokumentation](https://svelte.dev/docs/kit/introduction)

## Bibliotheken und Werkzeuge

- [Playwright](/de/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/de/migrate/svelte/tailwind/index.md)
- [Vit](/de/migrate/svelte/vite/index.md)
- [GSAP](/de/migrate/svelte/gsap/index.md)
- [SvelteKit](/de/migrate/svelte/sveltekit/index.md)
- [Vitest](/de/migrate/svelte/vitest/index.md)
- [svelte-i18n](/de/migrate/svelte/svelte-i18n/index.md)
