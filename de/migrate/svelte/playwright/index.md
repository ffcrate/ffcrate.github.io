# Playwright: FFCrate

Tool · Benötigen Sie einen Adapter

101.704 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/microsoft/playwright)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `getByRole, click, expect` | Knotensemantik, Rollen und Ereignisse |
| `test fixtures, page.goto, context.setOffline` | veröffentlichtes Web-Artefakt und Testkit |

## Funktion portieren

Lassen Sie die Browsertests am Rande des Web-Artefakts. Ändern Sie die Locatoren in die Rolle/Signatur von FFCrate und wiederholen Sie den Hydratationstest vor/nach der Hydratation. Verwenden Sie für native Szenen das FFCrate-Testkit und läuft auf Geräten.

### Entdecker und Veranstaltungen nach der Hydration

Stabile Rollen und verfügbare Namen erleichtern es, den Test nach dem Ändern des Baumes zu wiederholen.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Finden Sie den Button nach Rolle und Name und bestätigen Sie die Änderung im Text.

[Referenz zum Beispiel](/de/components/button/)

### SSR, Back und Offline

Speichern Sie E2E für den Browser-Host, native Skripte laufen Testkit. Vergleichen Sie HTML vor dem Herunterladen von Wasm und nach dem ersten Ereignis.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie den direkten Pfad und klicken Sie in der regulären und installierten Offline-Anwendung auf Zurück.

[Referenz zum Beispiel](/de/libraries/web/)

## Ergebnis prüfen

Führen Sie Direktlinks, Back, SSR, Offline, Tastatur und Screenshots auf verschiedenen Engines aus.

## Was FFCrate unterstützt

Playwright ist als Entwicklungswerkzeug geeignet, Anwendungspakete hängen nicht davon ab.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://playwright.dev/docs/intro)
