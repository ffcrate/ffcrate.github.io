# Stile und Themen

Setze Abstände und Farben mit geprüften Utility-Klassen. Gib Breiten oder den Auswahlzustand als Rust-Props weiter.

## Den Zähler nachbauen {#counter}

Der Zähler unten erhält den Zählerstand und die Aktions-ID. Klassen setzen Abstände und Theme-Farben. Setze den formatierten Wert und die Aktions-ID in geschweifte Klammern, damit Rust sie einsetzt. [Zähler ausprobieren](/playground/counter/)

```rust counter.rs
use ffcrate::{Node, view};

fn counter_view(count: u32, increment: u64) -> Node {
    let label = format!("Count {count}");
    view! {
        <View class="p-6 gap-4 bg-canvas">
            <Text class="text-2xl text-primary">{label}</Text>
            <Pressable class="p-3 bg-accent rounded-lg" action={increment}>
                <Text class="text-on-accent">Increment</Text>
            </Pressable>
        </View>
    }
}
```

Put plain text between `Text` oder `Heading` tags. Insert a value with `<Text>{label}</Text>`. Use a quoted Rust string in braces for characters such as emoji or the typographic ellipsis.

Inside a `View`, insert an optional node with `{child}` or a list or iterator with `{rows}`. Verwendung `{if error { <Text>Try again</Text> }}` for a conditional child. Interactive tags use their `action` as the key when you omit `key`. Give each control its own key when several controls share an action. If a class and a prop set the same property, the explicit prop wins.

Verwendung `sm:` und `md:` for viewport thresholds. Mark a parent with `@container` and use `@sm:` on its children for a width threshold inside the parent. See the [Tailwind utility map](/de/migrate/react-native/tailwind-classes/) for supported classes and host differences.

## Ordnen Sie eine Zeile oder Spalte {#layout}

Night Signal stellt die Karten im breiten Fenster in drei gleich breite Spalten. Auf dem Smartphone stehen Cover und Titel in einer Zeile. Setze den Abstand am Container, damit zwischen den Kindern gleich viel Platz liegt. [Kunst- und Layoutunterricht](/de/guides/start/components/)

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

Setze Richtung, Ausrichtung auf der Querachse, Umbruch und Basisgröße an `View`. Verwende Props oder Utility-Klassen. Wenn das Layout bei einer bestimmten Breite wechselt, lies den Viewport an dieser Stelle. [Ansicht und Layout](/de/libraries/layout/) · [Sichthaken](/de/libraries/hooks/#hook-window) · [Achsen in CSS Flexbox](https://www.w3.org/TR/css-flexbox-1/#box-model)

## Geben Sie Farben eine Rolle {#theme}

Verwende `ColorRole` für Farben, die dem Theme folgen. Gib Panel und Seitenhintergrund eigene Rollen und zeige einen Nebenstatus mit zurückhaltender Textfarbe. Verwende einen festen Farbton, wenn eine Diagrammreihe in beiden Themes dieselbe Farbe behalten soll. [Themen](/de/libraries/theme/) · [Palette](/de/components/palette/)

## Anwendung einer Variante {#variants}

Wähle den Stil für Auswahl oder Deaktivierung aus dem Modell. Night Signal ändert die Füllfarbe der aktiven Stimmungstaste und gibt ihren Auswahlzustand an assistive Technik weiter. Zeige bei einem fehlerhaften Feld zusätzlich zur Markierung eine Fehlermeldung. [Custom pressables](/de/guides/start/actions/)

## Prüfung an den Grenzen {#check}

Probiere einen längeren Titel im schmalen Fenster aus. Prüfe Umbruch, sichtbaren Fokus und erreichbare Touch-Ziele in beiden Themes. Ändere das Ziel einer Animation mitten im Übergang und wiederhole den Test mit reduzierter Bewegung. [Animation](/de/libraries/animation/)
