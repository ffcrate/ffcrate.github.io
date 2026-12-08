# Die Composable Architecture → FFCrate

Bibliothek · Teilabdeckung

15.047 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/pointfreeco/swift-composable-architecture)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Reducer, StoreOf, Action` | Typisiertes Modell und purer Reduce |
| `@Dependency, TestStore, Effect.cancel` | Dienstleistungen und kontrollierte Teams |

## Funktion portieren

Match Reducer, Action und State mit dem getippten Update. Definieren Sie für Scoped Stores die Übertragung von Ereignissen aus der Child-Szene, machen Sie die Effekte explizite Löschungsbefehle nach ID.

### Zustand, Aktion und Reducer

Speichern Sie die Enum der Aktionen und zerlegen Sie die Statusbereiche. Output Effects in den Anwendungsbefehlen.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Änderungen überprüfen**

Führen Sie eine Sequenz von Aktionen in zwei Implementierungen aus.

### Abhängigkeiten, Test Store und Stornierung

Ersetzen Sie die externe Quelle durch eine Testimplementierung. Legen Sie bei reversiblen Effekten die ID und die Regel bei der Deinitialisierung des Tochterbereichs fest.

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

Überprüfen Sie den Zustand nach Annullierung und Neustart.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Wiederholen Sie die ursprüngliche TestStore-Trace, Stornierung nach ID und Konflikt von zwei Antworten.

## Was FFCrate unterstützt

TCA-Abhängigkeitsüberschreibungen und Makrobeobachtungen müssen mit Diensten und Bildern abgeglichen werden.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://github.com/pointfreeco/swift-composable-architecture)
