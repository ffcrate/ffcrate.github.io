# Zersetzen → FFCrate

Bibliothek · Teilabdeckung

2.887 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/arkivanov/Decompose)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ChildStack, ComponentContext` | `NavigationStack + Scope` |
| `StateKeeper, InstanceKeeper, backHandler` | Öffentliches Snapshot und Übergangsmodell |

## Funktion portieren

Übertragen Sie die ID jedes Kindes in NavigationStack und schreiben Sie serialisierte Wiederherstellungsdaten.

### Destination und Kinderkontexte

Die Konfiguration des Child-Objekts übersetzt sich in Ansicht und Parameter und Identität in den Instanzschlüssel.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Änderungen überprüfen**

Öffnen Sie das gleiche Ziel zweimal und vergleichen Sie die Bedingung.

[Referenz zum Beispiel](/de/libraries/routing/)

### Wiedereinziehung und umgekehrter Übergang

Notieren Sie sich die serialisierten Felder und die Version. Wiederherstellen und Erstellen von Laufzeithandles separat.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Änderungen überprüfen**

Simulieren Sie den Tod des Prozesses und die Öffnung eines zuvor aktiven Kindes.

## Ergebnis prüfen

Überprüfen Sie den Prozess-Todesstapel, speichern Sie einen Entwurf eines inaktiven Kindes und stornieren Sie Remote-Kinderaufgaben.

## Was FFCrate unterstützt

Sie benötigen Ihr eigenes Persistenzmodell und einen eigenen Lifecycle-Adapter. Decompose library läuft nicht auf FFCrate.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://arkivanov.github.io/Decompose/)
