# Vue I18n → FFCrate

Bibliothek · Teilabdeckung

2.723 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/intlify/vue-i18n)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | Locale, Catalog und Plural |
| `d(), n(), locale.value, lazy messages` | Locale und eine Momentaufnahme der Einstellungen |

## Funktion portieren

Exportieren Sie Nachrichtenschlüssel, verständliche Werte und Plural-/Select-Regeln. Passen Sie das Format an das ffcrate-i18n-Verzeichnis an, speichern Sie Sprachfallbacks und Datumsformatierung.

### Kataloge, Fallback und Plural

Legen Sie die Schlüssel in ein überprüfbares Verzeichnis, vergleichen Sie die Pluralformen und das Fallback für fehlende Übersetzungen.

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

Überprüfen Sie 0, 1, 2 und 5 und das unbekannte Locale-Tag.

### Formate und dynamisches Locale

Datum und Nummer werden nach dem aktuellen Locale formatiert. Um die Sprache zu ändern, wechseln Sie nach dem Herunterladen den Anbieter und die Verzeichnisversion.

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

Ändern Sie das Gebietsschema mit dem offenen editierbaren Feld und überprüfen Sie die Eingabe.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Bidi, Plural in Arabisch, fehlendes Schlüssel- und Variablenformat in jedem Gebietsschema.

## Was FFCrate unterstützt

Das Nachrichtenformat und die Lazy Language Konnektivität müssen aufeinander abgestimmt werden. ICU/Plug-ins werden nicht automatisch importiert.

[FFCrate-Dokumentation](/de/api/#ffcrate-i18n) · [Primärquelle](https://vue-i18n.intlify.dev/guide/)
