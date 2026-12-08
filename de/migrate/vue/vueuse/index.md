# VueUse → FFCrate

Bibliothek · Benötigt einen Adapter

22.403 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vueuse/vueuse)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions , use_viewport , Host-Maßnahmen |
| `useEventListener, useStorage, useDebounceFn` | use_effect, Speicher, Anwendungstimer |

## Funktion portieren

Teilen Sie Composables in Host-Abonnements, Compute- und Browser-only-Funktionen auf.Fragen Sie für jede NutzungEventListener/useStorage/useMediaQuery den Eigentümer, die Implementierung und das Fallback.

### Fenster, Viewport und Messungen

Verwenden Sie für Workspace-Lösungen Fenstergrößen, für Browser-Medienfunktionen einen separaten Adapter.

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

Prüfen Sie die Anzahl der Größenänderungen ohne eine zwischengeschaltete negative Größe.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Medien, Events und Cleanup

Versetzen Sie Ihre Composables auf ihre Lebenszeit. Zeichnen Sie Ereignisse durch Bereinigung auf; entlarven Sie, wenn Sie nicht montiert sind.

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

Schließen Sie den Bildschirm, bevor der Timer ausgelöst wird, und prüfen Sie, ob keine Wirkung auftritt.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Re-Entry-Abonnement, Bereinigung, SSR ohne Fensterobjekte und unbekannte Geräte.

## Was FFCrate unterstützt

VueUse-Dienstprogramme werden individuell auf einen Hook, ein Systemmodul oder einen proprietären Code abgestimmt.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://vueuse.org/guide/)
