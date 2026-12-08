# Multiplatform komponieren → FFCrate

UI-Tulkit · Teilbeschichtung

19.513 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/JetBrains/compose-multiplatform)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## Funktion portieren

Verlegen von Composables, Modifier, Remember und CompositionLocal in das Schema, separat ausgeführte Verfügbarkeit. Komplexe gemeinsame Releases, aufgeschlüsselt nach Ziel-Hosts.

### Composable, Modifier und Theme

Verschieben Sie die Layouteinstellungen und die Reihenfolge der Messmodifikatoren. Verwenden Sie semantische Farben als Anwendungstoken auf allen Hosts.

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

Vergleichen Sie Größen und Schriftart auf Android und Desktop.

[Referenz zum Beispiel](/de/libraries/layout/)

### Zustand und Nebenwirkungen

Geben Sie die Statusschlüssel explizit frei, indem Sie Ressourcen freigeben, wenn Sie Abhängigkeiten ändern.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Änderungen überprüfen**

Umgestalten Sie die Karte, löschen Sie sie und überprüfen Sie die Bereinigung.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Kontrastbeschränkungen, Layoutrichtung, Animation und Lebenszyklusmodell von Android, iOS und dem Web.

## Was FFCrate unterstützt

Compose runtime, Skiko und Kotlin Native integrieren sich nicht automatisch in Rust Holz.

[FFCrate-Dokumentation](/de/libraries/layout/) · [Primärquelle](https://www.jetbrains.com/compose-multiplatform/)
