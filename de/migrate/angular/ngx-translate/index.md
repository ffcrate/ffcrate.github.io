# ngx-translate → FFCrate

Bibliothek · Teilabdeckung

4.660 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ngx-translate/core)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `TranslateService, TranslateLoader` | Locale und Katalog |
| `translate pipe, onLangChange, instant` | Context<Locale> und das beobachtete Bild |

## Funktion portieren

Verschieben Sie die Schlüssel, Sprachfallback und Substitutionen in das FFCrate-Verzeichnis.

### JSON Verzeichnisse und Fallback

Legen Sie die Schlüssel in den Katalog, den Sie überprüfen, und speichern Sie die Fallback-Regel.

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

Überprüfen Sie den fehlenden Schlüssel und das nicht unterstützte Tag.

### Pipes und Sprachumschaltung

Ersetzen Sie die Pipe durch eine Formatierungsfunktion außerhalb des Kontexts. durch Ändern der Sprache werden die zugehörigen Snapshot- und Feldsignaturen aktualisiert.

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

Schalten Sie die Sprache mit dem aktiven Formular und prüfen Sie den Entwurf.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie beim offenen Dialog, fehlendem Schlüssel und RTL-Richtung nach Sprachänderungen.

## Was FFCrate unterstützt

Downloader und Handler von fehlenden Übersetzungen übertragen sich als Adaptervertrag.

[FFCrate-Dokumentation](/de/api/#ffcrate-i18n) · [Primärquelle](https://ngx-translate.org/)
