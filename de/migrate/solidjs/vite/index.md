# Vite → FFCrate

Tool · Benötigen Sie einen Adapter

84.356 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vitejs/vite)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust / Wasm Build, Dev-Site, Hostkonfiguration |
| `base, publicDir, dist` | FFCrate Exporte und statische Ressourcen-Tracks |

## Funktion portieren

Für Rust / Wasm beginnen Sie mit dem FFCrate-Exportskript und lassen Sie das vorhandene Vite für den JS-Teil, bis es ausgegeben wird.

### Erstellen Sie einen Client, env und Proxy

Verschieben Sie Proxies, öffentliche Variablen und den Web-Einstiegspunkt separat. Rust / Wasm und der native Dev-Modus haben ihre eigenen Aktualisierungsschritte.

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

Führen Sie eine lokale Route mit einem Verwandten API und nachgewiesener Herkunft.

[Referenz zum Beispiel](/de/libraries/web/)

### Vermögenswerte, Basis und Freigabe

Überprüfen Sie den Root der Website und die Caching-Richtlinie. Legen Sie die öffentlichen Vermögenswerte in den Export oder geben Sie sie explizit an den Sammler weiter.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie eine tiefe URL, aktualisieren Sie die Seite und vergleichen Sie das Laden der Schriftart und des Bildes.

[Referenz zum Beispiel](/de/libraries/pack/)

## Ergebnis prüfen

Überprüfen Sie Build ohne Vite, Ressourcen-URLs, Origin SSR-Substitution und deaktivieren Sie Dev-only-Env-Schlüssel.

## Was FFCrate unterstützt

Die Vite und JS HMR Plug-Ins funktionieren nur an ihrem eigenen Baum.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://vite.dev/guide/)
