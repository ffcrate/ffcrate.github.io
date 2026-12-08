# Koin: FFCrate

Bibliothek · Kann umgezogen werden

10.032 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/InsertKoinIO/koin)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `module, single, factory` | Dienstleistungen, Merkmale und Lebensdauer Eigentümer |
| `main scope, scoped, test module` | provide_services und isolierte Einrichtungen |

## Funktion portieren

Vergleichen Sie Single/Factory/Scope. Verwenden Sie Services::scope für Override und Ihre eigenen Designer für Fabriken.

### Module und typisierte Abhängigkeiten

Passen Sie die Benutzeroberfläche in Kotlin mit dem Rust-Merkmal an. Erstellen Sie für eine Fabrik explizit ein Objekt, wenn Sie den gewünschten Bereich erstellen.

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

Ersetzen Sie den Adapter im Testbereich und kehren Sie zum Original zurück.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Scoped Instanzs und Test

Der Bereich des Bildschirms durch provide_services enthält nur lokale Änderungen, der Rest der Anker wird vererbt.

**Änderungen überprüfen**

Überprüfen Sie, dass nach dem Verlassen des Bereichs der ursprüngliche Dienst zurückkehrt.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Prüfen Sie nach einer anderen Instanz für zwei Fenster, überschreiben Sie den Tochterbaum und keinen zyklischen Block beim Start.

## Was FFCrate unterstützt

Auto-Scanning und Container Lifecycle Koin sind nicht tragbar.

[FFCrate-Dokumentation](/de/guides/architecture/) · [Primärquelle](https://insert-koin.io/docs/reference/introduction/)
