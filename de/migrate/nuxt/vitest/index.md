# Vitest → FFCrate

Tool · Benötigen Sie einen Adapter

17.633 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vitest-dev/vitest)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `test, expect, vi.mock` | Ladungstests, Merkmals- und Testdurchführung |
| `jsdom, fake timers, render` | FFCrate Testkit und Szenenzeit |

## Funktion portieren

Verhaltenstests werden in Rust-Einheitentests und Szenentests mit ffcrate-testkit übertragen.

### Clean Tests und Abhängigkeiten

Schreiben Sie die Business-Regel-Tests in Rust um. Ersetzen Sie die externe Quelle für das offensichtliche Merkmal und speichern Sie die ursprünglichen Eingaben und Antworten.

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

Die gleichen Armaturen sollten die gleichen Ergebnisse und Fehler erzeugen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### DOM, Timer und UI-Effekte

Für die Benutzeroberfläche separate Szenen aus dem Netzwerk. Browserteile überprüfen weiterhin E2E und die Rust-Szene läuft mit kontrollierter Zeit.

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

Vergleichen Sie das Tippen, Überführen und Warten ohne manuelle Verzögerungen.

## Ergebnis prüfen

Vergleichen Sie die Testergebnisse in beiden Versionen und überprüfen Sie das Bild mit der gleichen Größe und Schriftart.

## Was FFCrate unterstützt

Gefälschte Timer und JS-Mock-APIs werden durch gefälschte Rust-Dienste ersetzt. Browser E2E wird separat entfernt.

[FFCrate-Dokumentation](/de/api/#ffcrate-testkit) · [Primärquelle](https://vitest.dev/guide/)
