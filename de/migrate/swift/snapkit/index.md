# SnapKit: FFCrate

Bibliothek · Teilabdeckung

20.345 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/SnapKit/SnapKit)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `makeConstraints, edges, priority` | Ansicht, Raster, Polsterung, Abmessungen |
| `updateConstraints, remakeConstraints` | Größe geschossen, Requisiten ansehen |

## Funktion portieren

Konvertieren Sie makeConstraints und updateConstraints in Größenauflösung, Einrückung und Platzzuweisung in Ansicht. Speichern Sie verschiedene Layouts für den kompakten und breiten Modus.

### Einschränkungen und Unterbringung

Zuerst drücken Sie die Hauptachse und die Einbuchtungen aus und zerlegen Sie die komplexen gegenseitigen Zwänge der Gruppe in verschachtelte Behälter.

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

Vergleichen Sie die schmalen und breiten Versionen des Bildschirms.

[Referenz zum Beispiel](/de/libraries/layout/)

### Dynamische Einschränkungen und Größenänderung

Schalten Sie das Layout in das vereinbarte Fenster ein. Wenn die Geometrie animiert ist, legen Sie die Übergangszeit separat fest.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Änderungen überprüfen**

Drehen Sie das Gerät und überprüfen Sie, wo der Schwellenwert des neuen Layouts vorbeigeht.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie den großen Text, die unterschiedlichen Breiten, den Übergang zwischen den Orientierungen und die Tastaturgrenzen.

## Was FFCrate unterstützt

Für willkürliche Einschränkungen zwischen Baumzweigen werden explizite dimensionale Berechnungen oder ein nativer Repräsentationsadapter benötigt.

[FFCrate-Dokumentation](/de/libraries/layout/) · [Primärquelle](https://snapkit.github.io/SnapKit/)
