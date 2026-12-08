# Fast Refresh

Lade eine kompatible Rust-Szene während der Entwicklung neu. Der native Host behält dabei seinen Zustand.

Plattformen — macOS · Windows .

Der Entwicklungs-Host beobachtet das Szenenpaket und baut es inkrementell neu. Er lädt das neue Modul nach der ABI-Prüfung.

Halte Schlüssel und Zustandstypen beim Ändern einer Ansicht oder eines Handlers kompatibel. Ein geänderter Host oder eine neue Szenen-ABI braucht einen neuen Host-Build.

## Schnellstart

macOS oder Windows · Debug-Profil

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Lassen Sie in der natürlichen Host Text im Feld und ändern Sie dann den Unterschrift in Gallery/scene. Die nächste Arbeitsverarbeitung ersetzt die Szene.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! { <Column gap={8.0}>
        <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
        <Button key={replace} action={replace} label="Switch view version"/>
    </Column> }
}
```

## Rust API

### Host und Verbindung

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) Registriert die Pfade, die während der Entwicklung befolgt werden sollen.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) - Ersetzt die Implementierung der Szene durch eine vorgefertigte kompatible Assembly.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) - Exportiert den Eingangspunkt des Ersatzmoduls.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) - Gibt dem Host die Möglichkeit, ein Szenen-Update anzunehmen.

## Beschränkungen

- Nach dem Abby-Modifierungen müssen Hosts Arten oder natürliche Ressourcen neu zusammengestellt werden. Die lokalen Effekte werden nach erfolgreicher Ersatz der Szene heruntergeladen und wieder registriert.
