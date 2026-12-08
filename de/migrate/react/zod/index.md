# Zod → FFCrate

Bibliothek · Benötigt einen Adapter

44.601 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/colinhacks/zod)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, FromStr und Ergebnis |
| `discriminatedUnion, refine, optional` | Rust enum, Option, Domain Verifizierung |

## Funktion portieren

Speichern Sie die Parse/SafeParse-Regeln, -Verfeinerungen und -Anmeldekonvertierungen. Expressen Sie DTOs als Rust-Typen, geben Sie den Fehlerpfad an ein bestimmtes Feld zurück und halten Sie die Async-Prüfungen getrennt von Parse.

### Schematische Analyse und Transformation

Erfassen von Fehlern mit dem Pfad zum Feld am Formularrand.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die leere Eingabe, 0, Text und zulässigen Wert.

### Optionen, Verfeinerungen und Nullables

Unterscheiden Sie vor der Normalisierung zwischen dem fehlenden und dem leeren Wert, wenn der API ihn benötigt.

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

Von der alten Nutzlast erhalten Sie den gleichen Wert, lehnen Sie die unbekannte Option ab.

## Ergebnis prüfen

Verwenden Sie die gleichen gültigen und ungültigen JSON-Leuchten, einschließlich unbekannter Felder, Vereinigung und numerischer Grenzen.

## Was FFCrate unterstützt

FFCrate enthält keine gemeinsame Schaltungsmaschine oder Schemagenerierung von Zod.

[FFCrate-Dokumentation](/de/components/form/) · [Primärquelle](https://zod.dev/)
