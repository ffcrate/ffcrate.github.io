# Druide / Piet → FFCrate

Framework · Benötigen Sie einen Adapter

9.695 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/linebender/druid)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Data, Lens, WidgetPod` | Szene, Umfang und explizite Eingaben |
| `PaintCtx, Env, LifeCycle` | Grafiken, ColorRole und der Effekt |

## Funktion portieren

Wenn ein Projekt in der Vergangenheit Druid verwendet hat, wählen Sie Daten/Objektiv und Widget-Lebenszyklus.

### Daten, Linsen und WidgetPod

Übertragen Sie die Linsenprojektion als Lesefunktion und Schreibaktion. Bestimmen Sie die Unterbaum-ID unabhängig vom Wert.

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

Wenn ein Feld aktualisiert wird, behält das andere Panel seinen Status bei.

### Piet, Env und der Lebenszyklus

Übersetzen Sie das Thema in Rollen, zeichnen Sie Operationen so weit wie möglich in Knoten und Vektorressourcen, schießen Sie den gewünschten Lebenszyklus in Effekt und passen Sie ihn an.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Vergleichen Sie Theme, Zeichnung und Ressourcenfreigabe.

[Referenz zum Beispiel](/de/libraries/theme/)

## Ergebnis prüfen

Überprüfen Sie die Änderung in verschachtelter Struktur, Fokus, Clips und IMEs.

## Was FFCrate unterstützt

Druid und Specialty Piet Backends sind nicht in der Laufzeit enthalten.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://github.com/linebender/druid)
