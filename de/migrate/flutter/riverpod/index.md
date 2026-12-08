# Riverpod FFCrate

Bibliothek · Teilabdeckung

7.437 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/rrousselGit/riverpod)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | Dienste, use_service, Abonnement |
| `FutureProvider.family, AsyncValue, autoDispose` | Resource<Result>, Key ID und Cancellation |

## Funktion portieren

Anbieter zu typisierten Diensten und Repositories verschieben. AsyncValue save as enum states, family as map by parameters, autoDispose as the owner closing the task in cleanup.

### Provider, Scope und Override

Übertragen Sie die Service-Fabriken auf die Root- und Nest-Bereiche. read/watch unterscheiden sich durch die Notwendigkeit, die Ansicht zu aktualisieren.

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

Ersetzen Sie die API in einem Bereich und schauen Sie sich den Zustand des Nachbars an.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### AsyncValue, Familien und autoDispose

Laden/Daten/Fehler als separate Zustände verschieben. Der sich ändernde Parameter erzeugt einen neuen Abfrageschlüssel; Bereinigung beim Demounting konfigurieren.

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

Leave during Future und melden Sie sich bei einer anderen Instanz mit einer neuen Einstellung an.

## Ergebnis prüfen

Überprüfen Sie Override im Test, Stornierung auf Pflege, Snapshots von zwei Einstellungen und Update-Anbieter bei Rückkehr.

## Was FFCrate unterstützt

Provider Graph und Riverpod-Kraft-Wärme-Kopplung werden nicht automatisch aufgebaut.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://riverpod.dev/docs/introduction/getting_started)
