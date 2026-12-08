# DevTools

Untersuche den eingebundenen Baum, ändere unterstützte Hook-Werte und miss Renderzeit, Speicher und Callback-Raten pro Thread.

Plattformen — macOS · Windows · Web.

Wähle im Debug-Build einen eingebundenen Knoten und prüfe seine Hook-Slots. Unterstützte Werte kannst du ändern. Der Profiler erfasst Komponentenauswertung und Baumänderungen.

Jeder Thread-Graph zählt abgeschlossene Display- oder Ereignisschleifen-Callbacks pro Sekunde. Speicher und Anzahl der Ansichten stehen in eigenen Zählern.

## Schnellstart

Debug-Profil · aus der Wurzel des Repository

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

Öffnen Sie Counter und wählen Sie Inspect. Wählen Sie CounterView in Components und zeichnen Sie die nächste Änderung in Profiler auf.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### Anschluss und Holz

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) - Verbindet den Inspektor mit dem Debug-Host.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) - Bilder des Baumes, Zustand und Berechnungen.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) Name und Wert für die ausgewählte Kopie.

### Flüsse und Messungen

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) - Registriert den anwendungsgesteuerten Stream.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) - Sammelt Feedback aus dem Flusszyklus.
- [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) Sammelt die Häufigkeit der Callback-Ausführung.

## Beschränkungen

- Das Web-Panel messen requestAnimationFrame der Hauptstrom und registrierte Web Workers. In einem nativen Host, die eigenen Strome nach der Registrierung von Sonden sichtbar.
