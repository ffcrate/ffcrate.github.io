# Slint Dolmetscher → FFCrate

Bibliothek · muss hinzugefügt werden

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | view!, Scene und Compilertime Layout |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## Funktion portieren

Erfassen Sie die Möglichkeit, benutzerdefinierte .slint-Dateien herunterzuladen. Kompilieren Sie die Schnittstelle in Rust und verwenden Sie bei der Entwicklung Fast Refresh-Szenenersatz. Beschränken Sie in Laufzeitszenarien die Eingaben auf das Betreffschema.

### Beladungs-UI und Bindungseigenschaften

Extrahieren Sie Struktur, Bindung und Rückruf von .slint zu typisiertem Rust . Dynamisch geladene Bildschirme bewerten separat unter Vertrag.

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

Vergleichen Sie die Eingabeeigenschaft und den Callback der Originalszene.

### Bearbeitung des Arbeitszyklus

Verschieben Sie die Live-Vorschau in den Entwicklerzyklus auf den gleichen Vorrichtungen. Wählen Sie für die Laufzeitkonfiguration ein unterstütztes Datenmodell anstelle von Programmtext.

`fast_refresh.rs`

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

**Änderungen überprüfen**

Ändern Sie die Signatur und prüfen Sie, ob sich das Vermögen noch in der Debugging-Szene befindet.

[Referenz zum Beispiel](/de/libraries/fast-refresh/)

## Ergebnis prüfen

Überprüfen Sie den Fehler bei einer unbekannten Option, speichern Sie den Status beim Aktualisieren und erlauben Sie dynamische Datenformulare.

## Was FFCrate unterstützt

FFCrate enthält keinen deklarativen UI-Interpreter für Benutzerdateien.

[FFCrate-Dokumentation](/de/libraries/fast-refresh/) · [Primärquelle](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
