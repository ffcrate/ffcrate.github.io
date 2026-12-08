# Storybook

Probiere gemeinsame Szenen in nativen und Web-Hosts aus, ändere Parameter und teste ausführbare JSX-Beispiele.

Plattformen — macOS · Windows · Web.

`ffcrate-gallery-scene` enthält die gemeinsamen Stories. `ffcrate-gallery` öffnet sie auf dem Desktop, `ffcrate-web-storybook` exportiert sie als HTML und Wasm.

Der native Debug-Host kann das Szenenmodul aus `ffcrate-gallery-live-scene` neu laden. Die Dokumentation bindet die Browser-Stories ein.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Wählen Sie in der Seitenleiste eine Komponente, Bibliothek, Ansicht oder ein Szenario. Gemeinsame Storys stehen im Browser und im nativen Katalog zur Verfügung.

## JSX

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

## Verwendung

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
            <Button key={switch} action={switch} label={label}/>
            <View class="gap-2">{rows}</View>
        </View>
    }
}
```

## Rust API

### Katalog

- [`Story`](/api/rust/ffcrate_gallery_scene/catalog/struct.Story.html) Name, Beschreibung, Plattform und Bühnenbaufunktion.
- [`StoryView`](/api/rust/ffcrate_gallery_scene/catalog/struct.StoryView.html) Modell, Seiteneinstellungen und aktueller Host.
- [`Availability`](/api/rust/ffcrate_gallery_scene/catalog/enum.Availability.html) General, nativer oder Browserverlauf.
- [`catalog::listed`](/api/rust/ffcrate_gallery_scene/catalog/fn.listed.html) Stories beim Host verfügbar.

### Gastgeber

- [`Gallery`](/api/rust/ffcrate_gallery_scene/struct.Gallery.html) - Szene und Handler des nativen Katalogs.
- [`Storybook`](/api/rust/ffcrate_web_storybook/struct.Storybook.html) - Browser-Katalogszene.

## Beschränkungen

- Browserprofile bilden Gerätegröße und sichere Bereiche ab. Prüfen Sie Systemfunktionen im nativen Host der Zielplattform.
