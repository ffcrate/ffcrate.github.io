# Jetpack komponieren → FFCrate

UI-Tulkit · Teilbeschichtung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Node, View und Content Features |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## Funktion portieren

Composables, Modifier-Layout/Input-Semantik und rememberSaveable auf Node, GestureDetector, Hooks und explizit gespeicherte Snapshots übertragen. Überprüfen Sie die flachen, LazyColumn und verschachtelten Scrolling-Bäume einzeln.

### Composite- und Slots

Übertragen Sie die Eingaben als Rust-Werte, empfangen Sie das Kind für die Slot-Komponente, speichern Sie die Listen-ID aus dem Modell.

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

Vergleichen Sie die Substitution von zwei verschiedenen Linien.

### Rekomposition, Erinnern und Effekte

Slots sind die Namen von Hooks. Effekte sind die externe Arbeit von Commit, Abhängigkeiten sind erforderlich, um sich neu zu registrieren.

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

Überprüfen Sie die Neugestaltung mit einem neuen Schlüssel und den Lebenszyklus des Effekts.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie TalkBack, RTL und Android Zurück Versand nach Neuzusammensetzung und Wenden.

## Was FFCrate unterstützt

AndroidView und integrierte Oberflächen benötigen einen nativen Adapter. Compose Runtime läuft nicht.

[FFCrate-Dokumentation](/de/libraries/layout/) · [Primärquelle](https://developer.android.com/compose)
