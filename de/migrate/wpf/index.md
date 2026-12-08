# WPF → FFCrate

Portiere eine XAML-Ansicht und vergleiche Bindings, Befehle und Validierung mit dem Original.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | Node, view!, Line-Funktion |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | WindowSpec, Events und Node Semantik |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### XAML und Datatemplate

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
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

### Binding, ICommand und ViewModel

Wählen Sie ViewModel-Werte im Modell, CanExecute in der Verfügbarkeitsberechnung und PropertyChanged im Abonnement.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie für dasselbe Modell, ob visuell aktiviert und mit der gleichen Regel gehandelt wird.

### Ressourcen, Gitter und Verzierungen

Ressourcen in Token und Layoutregeln verschieben. Adorner, der relativ zum Element gemessen wird, drückt die positionierte Ebene aus.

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

Überprüfen Sie die beiden Themen, den DPI und die Sichtbarkeit der Ebene über dem Rahmen.

[Referenz zum Beispiel](/de/libraries/layout/)

### Windows, Dispatcher und UI Automation

Senden Sie Fenster und Befehle über den bereitgestellten Host. Überprüfen Sie die Rollen separat und fokussieren Sie sie mit Windows UI Automation.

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

Testen Sie Cold Start, Modal Owner, Tab und Signaturlesen.

[Referenz zum Beispiel](/de/libraries/desktop/)

7.773 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/dotnet/wpf)

## Vergleich mit FFCrate

### Modell und Schnittstelle

#### `WPF`

WPF verbindet XAML-Vorlagen mit Befehlen und bindet Windows.

[Projektdokumentation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate beschreibt den Zustand und die Aktionen in Rust und verwendet dann einen gemeinsamen Baum für Windows und andere Hosts.

[FFCrate-Dokumentation](/de/libraries/core/)

### Windows und Dokumente

#### `WPF`

WPF integriert native Fenster-, Druck- und Windows-Desktop-Interaktionen.

[Projektdokumentation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

FFCrate fügt seine eigenen Fensterbefehle, Titelleiste und Ereignissteuerung hinzu.Der freigegebene Bildschirm kann Systemdokumente verwenden, drucken und eingehendes Ziel teilen über FFCrate-Pakete.

[FFCrate-Dokumentation](/de/libraries/desktop/)

## Ursprüngliches Verhalten erfassen

Entfernen Sie IDataErrorInfo, ICommand, ObservableCollection, virtualisierende Panels, Dispatcher und benutzerdefinierten UI-Automatisierungsanbieter.

## Ansicht portieren

Übersetzen von ControlTemplate in Node-Funktionen, Tabelle in ffcrate-table mit stabiler ID, Befehle in Aktion. Lassen Sie das Fenster mit HWND zum alten Host, bis Sie den Port überprüfen.

## Daten und Host

Wiederverwendung des HTTP/IPC-Domänenvertrags. Match ViewModel-Abonnements für das Szenenmodell. Die Interprozessbibliotheken verbinden sich auf der Anwendungsseite.

## Beide Versionen vergleichen

Überprüfen Sie die Automatisierungs-Benutzeroberfläche, den DPI mit mehreren Bildschirmen, die Tab-Reihenfolge, die lokalisierte Nummerneingabe und die große Tabellensortierung.

[Projektdokumentation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## Bibliotheken und Werkzeuge

- [SQLite](/de/migrate/wpf/sqlite/index.md)
- [MahApps.Metro](/de/migrate/wpf/mahapps/index.md)
- [WinUI / Windows App SDK](/de/migrate/wpf/winui/index.md)
- [SkiaSharp](/de/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/de/migrate/wpf/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/de/migrate/wpf/community-toolkit/index.md)
- [Microsoft Edge WebView2](/de/migrate/wpf/webview2/index.md)
