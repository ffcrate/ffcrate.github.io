# Avalonia → FFCrate

Übertrage XAML-Bindings und Ressourcenstile eines Bildschirms und prüfe ihn auf jedem Desktop-Ziel.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | Node, view!, Assemblerfunktion |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | Ansicht, Klassen!, Farbrollen |
| `ApplicationLifetime, TopLevel` | WindowSpec, Plattformadapter |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### AXAML, Vorlagen und Kontrollen

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Änderungen überprüfen**

Reorder two records with the same title and check that their identities stay distinct.

### ReactiveUI und Teams

Bestimmen Sie das Bild, das Sie sehen, die Berechtigung des Befehls und den Zeitpunkt der Reinigung. Schieben Sie das Update erst, nachdem Sie die Quelle geändert haben.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Änderungen überprüfen**

Überprüfen Sie zwei Abonnements und geben Sie eines frei, wenn Sie gehen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Stile, Pseudoklassen und Einrückungen

Ersetzen Sie Selektoren durch explizite Optionen und Klassen. Verwenden Sie für Farben semantische Rollen, um Themen zu erhalten.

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

Überprüfen Sie Hover, Fokus und System Change Light Theme.

[Referenz zum Beispiel](/de/libraries/theme/)

### Windows-Hosts und Plattformmatrix

Bereitstellen des Starts auf gültigen FFCrate-Hosts: Vor dem Wechseln überprüfen Sie die Systemfunktionen, DPI und die Barrierefreiheitsunterstützung auf dem Zielbetriebssystem.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Schließung des Kinderfensters und der verbleibenden aktiven Hauptinstanz.

[Referenz zum Beispiel](/de/libraries/desktop/)

31.912 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/AvaloniaUI/Avalonia)

## Vergleich mit FFCrate

### Markup auf verschiedenen Hosts

#### `Avalonia`

Avalonia verwendet XAML, Anker und Vorlagen für die plattformübergreifende Benutzeroberfläche.

[Projektdokumentation](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate beschreibt die Darstellung von Rust-Funktionen und Makros-Ansicht!, wobei Modell und Host getrennt werden. Webhost gibt semantische DOM-Elemente für denselben Knoten aus.

[FFCrate-Dokumentation](/de/libraries/core/)

### Status der Eröffnung und Umsiedlung

#### `Avalonia`

Avalonia verbindet den Zustand des Bildschirms und die Kinderansichten durch Vorlagen und Eigenschaften.

[Projektdokumentation](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

In FFCrate können Sie den Zustand nach Route-Instanz speichern, und ein separater Editor mit GlobalId kann zwischen Layer und Inline-Markup verschoben werden.

[FFCrate-Dokumentation](/de/components/portal/)

## Ursprüngliches Verhalten erfassen

Markieren Sie Styles/TemplatedControl, IDataTemplate, Dispatcher und Linux, macOS, Windows, iOS, Android, Webplattformen.

## Ansicht portieren

Verwandeln Sie ViewModel in Snapshots und Aktionen, Ressourcenwörterbücher in Token. Übersetzen Sie Listen/Menüs in Node. Wählen Sie einen Pilot-Host für die eigentlichen Projektplattformen.

## Daten und Host

Machen Sie die Grenzen von ReactiveUI und Systemdiensten klar, lassen Sie den C#-Code bei Bedarf hinter dem Protokoll und vereinbaren Sie Skia-Erweiterungen und deren Teststandards.

## Beide Versionen vergleichen

Vergleichen Sie Fokustraversal und Zwischenablage, Texteingabe und Benutzeroberfläche, die separat auf nativen und Webhosts aufgenommen wurden.

[Projektdokumentation](https://docs.avaloniaui.net/)

## Bibliotheken und Werkzeuge

- [ReactiveUI](/de/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/de/migrate/avalonia/skia-sharp/index.md)
- [CommunityToolkit.Mvvm / Maui](/de/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/de/migrate/avalonia/fluentavalonia/index.md)
- [Microsoft Edge WebView2](/de/migrate/avalonia/webview2/index.md)
- [Wayland / Linux Desktop](/de/migrate/avalonia/wayland/index.md)
