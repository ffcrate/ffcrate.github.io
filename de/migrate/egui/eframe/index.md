# eframe → FFCrate

Bibliothek · Benötigt einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | Desktop: Anwendung und WindowSpec |
| `Storage, App::save` | Versioniertes Bild und Speicher |

## Funktion portieren

Nehmen Sie das eframe::: App::update in Szene und die Domänenstruktur CreationContext zum Host-Assemblerpunkt. Bewegen Sie die Fenstereinstellungen und Persistenztasten separat.

### Start-, Fenster- und Ereignisschleife

Übertragen Sie die Plattformkonfiguration und die Fenstereigenschaften an den OS-Host. Die Funktionen, die das eframe im Update geworfen hat, werden an Scene übertragen.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Änderungen überprüfen**

Öffnen und Wiederherstellen des Fensters nach dem Aufwickeln.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Erhaltung des eframe-Zustands

Sammeln Sie nur benutzerdefinierte Einstellungen, bereiten Sie die Exportversion vor, erstellen Sie beim Öffnen native Ressourcen.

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

Open speichert die alte Version und stellt das Layout wieder her.

## Ergebnis prüfen

Überprüfen Sie Redraw on Demand, Booten beim Start, State Saving und einige Fenster.

## Was FFCrate unterstützt

Glow und wgpu eframe Modi verbinden sich nicht als Backend von FFCrate.

[FFCrate-Dokumentation](/de/libraries/desktop/) · [Primärquelle](https://docs.rs/eframe/latest/eframe/)
