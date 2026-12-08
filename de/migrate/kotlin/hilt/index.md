# Dolch / Hilt → FFCrate

Bibliothek · Benötigt einen Adapter

17.689 GitHub · Dolch Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/google/dagger)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Module, @Binds, @Qualifier` | Dienste, Rust-Merkmal oder neuer Typ |
| `@AndroidEntryPoint, @TestInstallIn` | Hostzusammensetzung und provide_services |

## Funktion portieren

Übersetzen von Modulen/Bindungen, Scope-Singletons und Qualifiern in Konstruktoren und typisierte Services. Android Activity/Service speichert Plattformbrückenabhängigkeiten.

### Bindungen, Scopes und Qualifier

Reduzieren Sie die Bindung an den Rust-Typ und teilen Sie mehrdeutige Instanzen mit neuen Typen.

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

Arbeits- und Testinstanzen sind in ihren jeweiligen Feldern erlaubt.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Komponenten und Testaustausch

Der Host erstellt den Root-Bereich. Der Bildschirm erhält nur die gewünschten Ports, der Test ersetzt einen Port durch den Tochter-Scope.

**Änderungen überprüfen**

Führen Sie die Szene mit unzugänglichem Service und Fixture.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Test-Override, fehlenden Service-Fehler, mehrere Fenster-Bereich und Aktivität neu erstellen.

## Was FFCrate unterstützt

Die Anmerkungen und der Dolchgraph werden nicht automatisch für Rust kompiliert.

[FFCrate-Dokumentation](/de/guides/architecture/) · [Primärquelle](https://dagger.dev/hilt/)
