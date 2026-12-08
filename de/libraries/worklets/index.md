# Threads und Aufgaben

Führe Aufgaben auf benannten Hintergrund-Workern aus und melde Fortschritt, Ergebnis oder Abbruch an die Szene.

Plattformen — macOS · Windows · Web.

Registriere das Programm beim Host und starte es aus einem Handler. Fortschritt und Ergebnis kommen als Aktion bei der Szene an.

Der Desktop-Host nutzt native Threads für Hintergrundarbeit. Web Storybook führt Wasm-Aufgaben in einem Web Worker aus. DevTools zeigt die registrierten Schleifen.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Thread Load starten Sie zwei Strömungen. Schalten Sie die UI-Elemente, bis Fortschritte in der Szene kommen.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### Von der Seite des Scenes

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) verknüpft den benannten Stream mit der Komponenteninstanz.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) Sendet Start-, Lösch- und Stoppbefehle.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) - Das Befehlsprotokoll zwischen der Bühne und dem Host.
- [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) Prozesse hosten Ereignisse im Kontext einer Komponente.

### Host und Hintergrund Aufgaben

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) - Registriert den Prozessor mit der Programm-ID.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) Es überträgt den Fortschritt und liefert ein Stornierungssignal.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) Passt die periodische Hintergrundarbeit des Hosts an.

## Beschränkungen

- Die Arbeit im Host ist kooperativ. Der Prozessor muss das Ablehnungs-Signal überprüfen und zwischen den Portionen abgeschlossen werden. Web-History startet seine Programme in Web Workers.
