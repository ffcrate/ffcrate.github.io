# Erstes Fenster starten

Öffne Night Signal und sieh dir an, wie eine Rust-Szene den Inhalt eines nativen Fensters liefert.

[Quick Start Überblick](/de/guides/start/index.md)

## Zwischenstand starten {#run}

Führe den Befehl im FFCrate-Repository mit stabilem Rust aus. Installiere unter macOS die Xcode Command Line Tools. Unter Windows brauchst du die Rust-Toolchain für MSVC und die C++-Buildtools. [Rust installieren](https://www.rust-lang.org/tools/install)

```sh
cargo run --locked --offline -p ffcrate-night-signal -- first-window
```

Im Fenster erscheint Relay at Dusk neben dem Foto eines Radioteleskops. Verkleinere das Fenster, bis das Foto über dem Titel steht. Das Argument nach `--` wählt diesen Zwischenstand aus.

## Szene mit dem Fenster verbinden {#entry}

`Application` startet den nativen Host mit deiner Szene. `WindowSpec` setzt die anfängliche Fenstergröße und den Titel. Beim Verarbeiten von Ereignissen übergibt der Host das Fenster und die Route an `Scene::view`.

```rust src/main.rs
fn start(lesson: Lesson, path: &str) -> Result<(), String> {
    let scene = NightSignal::new(lesson, path).poll_on_native();
    Application::new(scene)
        .task(POLL_PLAYHEAD, || {
            std::thread::sleep(Duration::from_millis(330));
            Ok(String::new())
        })
        .run(WindowSpec::new("Night Signal", "/", 870, 670))
}
```

## Größe des Scrollbereichs festlegen {#tree}

In `artwork.rs` stehen Kopfzeile, Scrollbereich und optionaler Player untereinander. Mit `flex(1.0)` nimmt der Scrollbereich die übrige Höhe ein. Wenn der Katalog wächst, scrollen die Karten in diesem Bereich und der Player bleibt darunter sichtbar.

```rust src/artwork.rs
pub(crate) fn shell(
    lesson: Lesson,
    route: &str,
    page: Node,
    dock: Option<Node>,
    wide: bool,
) -> Node {
    let bottom = (!wide && lesson >= Lesson::Navigation)
        .then(|| crate::panel::bottom_navigation(route, lesson));
    view! {
        <View class="flex-1" theme={Theme::Dark} background={PAGE}>
            {header(lesson, route, wide)}
            <ScrollView class="flex-1" key={if route == "discover" { 10 } else { 11 }} padding_xy={(16.0, 10.0)}>
                {page}
            </ScrollView>
            <View padding_xy={(if wide { 14.0 } else { 12.0 }, 6.0)} gap={7.0}>
                {dock}
                {bottom}
            </View>
        </View>
    }
}
```

Ändere den Randabstand des Scrollbereichs von `16.0` auf `24.0` und starte das Beispiel erneut. Die hervorgehobene Karte rückt an beiden Seiten nach innen, die Kopfzeile bleibt an ihrem Platz.

## Ein eigenes Projekt anlegen {#own-project}

Starte für eine eigene App den Projektgenerator. Er legt eine Anwendung und ein Storybook mit derselben lokalen UI-Bibliothek an. Den Kurs kannst du im Night-Signal-Beispiel fortsetzen.

```sh
tools/agent/ffcrate-agent new listening-app --directory ../listening-app
cd ../listening-app
cargo run --locked --offline
```

In PowerShell startest du den Generator mit `python tools/agent/ffcrate-agent new listening-app --directory ../listening-app`. [Projektstruktur](/de/guides/project-structure/)
