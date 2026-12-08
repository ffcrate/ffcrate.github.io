# Tailwind CSS → FFCrate

Werkzeug · Teilbeschichtung

99.118 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/tailwindlabs/tailwindcss)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `flex, grid, gap, p-*` | View und Klassen! |
| `dark:, hover:, sm:, arbitrary values` | Rolle der Farben, Zustand der Benutzeroberfläche, Fenstermetriken |

## Funktion portieren

Verschieben Sie die Palette und die Intervalle in semantische Klassen. Ersetzen Sie die Flex/Grid- und Hover/Fokus-Zustände durch unterstützte FFCrate-Dienstprogramme. Optionen für die Bildschirmgröße, legen Sie sie in ein Layout.

### Utilities und Layout

Unterstützte Utilities in kompatible FFCrate-Klassen umschreiben. CSS-spezifische Werte werden durch Sichtfelder dargestellt.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie Richtung, Lücke, Umschlag und Min-Größe in einem engen Behälter.

[Referenz zum Beispiel](/de/libraries/layout/)

### Themen und Modalitäten

Übertragen Sie die Bedeutung des Themas als Rolle. Breakpoint berechnen aus der Messung und Dropdown-Selektoren aus dem Zustand der jeweiligen Komponente.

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

Ändern Sie das Motiv und wiederholen Sie den Test auf einem schmalen und breiten Bildschirm.

[Referenz zum Beispiel](/de/libraries/theme/)

## Ergebnis prüfen

Vergleichen Sie die Reihenfolge der Überdefinitionen, Zeilenübertragungen, Größen bei 320 und 1440 px, RTL und hohem Kontrast.

## Was FFCrate unterstützt

Das Framework zerlegt Tailwind-Konfiguration und willkürliches CSS auf nativer Canvas nicht.

[FFCrate-Dokumentation](/de/guides/styling/) · [Primärquelle](https://tailwindcss.com/docs/styling-with-utility-classes)
