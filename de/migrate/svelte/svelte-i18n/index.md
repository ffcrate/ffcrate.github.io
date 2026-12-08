# svelte-i18n → FFCrate

Bibliothek · Teilabdeckung

1.378 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/kaisermann/svelte-i18n)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `init, addMessages, $format` | Locale, Catalog und Locale Fallback |
| `locale.set, waitLocale, dictionary` | Kontext und Foto Upload |

## Funktion portieren

Übertragen Sie Ihre Nachrichtenwörterbücher, den Locale-Speicher und das Fallback in das FFCrate-Verzeichnis und definieren Sie das Swap-Format, die Währungen, die Daten und die Sprache des ersten SSR-Rahmens.

### Wörterbuchregistrierung und Formatierer

Namespace-Schlüssel und Fallback speichern. Überprüfen Sie die verschiedenen Formen der Nummer mit alten Vorrichtungen.

`locale.rs`

```rust
#[cfg(feature = "i18n")]
use ffcrate::i18n::Locale;

#[cfg(feature = "i18n")]
fn format_count(preferred: &[&str], fallback: Locale, total: i64) -> String {
    let locale = Locale::choose(preferred.iter().copied(), fallback);
    locale.integer(total)
}
```

**Änderungen überprüfen**

Öffnen Sie die Seite in zwei Sprachen und überprüfen Sie die Zahlen.

### Lokale und async-Nachrichten ändern

Aktualisieren Sie den Bereich, sobald das Wörterbuch fertig ist. Für SSR übergeben Sie das erste Gebietsschema zusammen mit den Daten, um zu vermeiden, dass die Signatur beim Hydrieren geändert wird.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie das erste HTML in der gewünschten Sprache und ändern Sie das Locale aus dem Formular.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie die Sprache beim direkten Einloggen in die URL und nach dem Herunterladen von Wasm . Fügen Sie den RTL-Test, Plural und unbekannten Schlüssel hinzu.

## Was FFCrate unterstützt

Bei komplexen Nachrichten passen Sie zuerst die ursprüngliche ICU-Syntax mit den lokalen Verzeichnisformaten ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-i18n) · [Primärquelle](https://github.com/kaisermann/svelte-i18n)
