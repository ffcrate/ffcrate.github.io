# Storybook → FFCrate

Werkzeug · Teilbeschichtung

91.873 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/storybookjs/storybook)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `CSF, args, decorators` | Szene, historische Eingaben, Fixture |
| `play, viewport, addons` | FFCrate Testkit und Storybook von Host |

## Funktion portieren

Verschieben Sie jede CSF-Story in eine Szene mit vorhersagbaren Daten und Optionen. Verwenden Sie ein gemeinsames Verzeichnis für Desktop und DOM, schreiben Sie Plattformskripte, wo Sie sie haben möchten.

### Geschichten und Parameter

Ersetzen Sie args durch getippte Eingaben, Dekorateure durch die allgemeine Szenenschale und markieren Sie die vorherigen Lade- / Leer- / Fehlerzustände als Optionen.

`storybook.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie einen direkten Link zum Fehlerzustand und wiederholen Sie dies auf dem nativen Host.

[Referenz zum Beispiel](/de/libraries/storybook/)

### Interaktionen, Bilder und Plattformen

Verknüpfen Sie das Skript mit einem Knoten- oder Rollennamen und einer festen Größe.

`preview.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie den Fokus, die Klicks und den Rahmen einer Geschichte auf den beanspruchten Plattformen.

[Referenz zum Beispiel](/de/libraries/preview/)

## Ergebnis prüfen

Überprüfen Sie die URL des Verlaufs, das Thema, die Tastatur und die Verfügbarkeit.

## Was FFCrate unterstützt

Die Controller, Dekorateure und Addons von JS werden nicht geladen.

[FFCrate-Dokumentation](/de/libraries/storybook/) · [Primärquelle](https://storybook.js.org/docs/writing-stories)
