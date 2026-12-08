# Vuetify → FFCrate

Bibliothek · Teilabdeckung

41.048 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vuetifyjs/vuetify)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | Ansicht, Raster, ColorRole und Viewport |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## Funktion portieren

Recode Theme Rollen und Größen, v-Modell zu Wert und Aktion, v-Daten-Tabelle zu ffcrate-table . Composite Popover und Menü wieder zusammensetzen mit Layer und Fokussteuerung.

### Gitter, Themen und Haltepunkt

Übertragen Sie Spannweiten und Haltepunkte über den Arbeitsbereich, nehmen Sie die Tokens in semantische Rollen.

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

Überprüfen Sie den Wechsel von einer zu zwei Spalten und ändern Sie das Thema.

[Referenz zum Beispiel](/de/libraries/layout/)

### Felder, Dialog und VMenu

Layer-Öffnung und Feldwert werden nach state festgelegt.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Änderungen überprüfen**

Vergleichen Sie Fokus und Schließen mit einem Klick von außen.

[Referenz zum Beispiel](/de/components/dialog/)

## Ergebnis prüfen

Vergleichen Sie Feldfehler, Tastaturnavigation, Sortierung und responsive Dichte.

## Was FFCrate unterstützt

Theme-Generator und die Materialkomponenten verhalten sich unterschiedlich, und Sie benötigen Bilder für jedes Thema.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://vuetifyjs.com/en/)
