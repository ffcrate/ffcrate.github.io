# Feste Primitiven → FFCrate

Bibliothek · Benötigt einen Adapter

1.580 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/solidjs-community/solid-primitives)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect, Aufräumen und Lagern |

## Funktion portieren

Identifizieren Sie die verwendeten Browser-Primitiven. Abonnements und Netzwerk-Handler verbinden sich mit dem Besitzer der Szene, Clean Computing bewegen sich in Memo.

### Primitive der Messung und Resize

Für das Fensterlayout ist die Messung des Arbeitsbereichs zu verwenden, wobei die Elementdimensionen im entsprechenden Layout des Hosts zu beobachten sind.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**Änderungen überprüfen**

Ändern Sie die Größe des Fensters zweimal und überprüfen Sie den Kompaktmodus.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Speicherung, Ereignisse und Umfang

Wählen Sie die gewünschten Lifecycle-Primitiven aus und verschieben Sie das Abonnement zusammen mit der Bereinigung.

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

Entfernen Sie die Komponente und wiederholen Sie das externe Ereignis.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie die Bereinigung beim Verlassen der Route, Re-Abonnement und Verhalten im SSR.

## Was FFCrate unterstützt

Quellen, die mit Browser-APIs verknüpft sind, werden nach Hosts überprüft und separat übertragen.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://primitives.solidjs.community/)
