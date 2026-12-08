# WinUI / Windows App SDK → FFCrate

Portiere ein WinUI-Fenster oder eine Seite. Lass Windows-Aktivierung und Paketierung beim Host.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | Node, view!, Line-Funktion |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | WindowSpec und TitleBar |
| `AutomationPeer, FocusManager` | Node und ElementRef Semantik |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Elemente, x:Bind und DataTemplate

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Änderungen überprüfen**

Toggle the flag and keep the enclosing row identity unchanged.

### Windows, AppWindow und Titelleiste

Position, Modi, Chrom- und interaktive Zonen der Kappe verschieben. Passen Sie die Verfügbarkeit der Tasten und den Drag-and-Drop-Bereich an.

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

Ziehen Sie das Fenster und überprüfen Sie Maximieren / Wiederherstellen von der Tastatur.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Rollen, Action und Fokus

Speichern Sie die Rolle, den Namen, die verfügbaren Aktionen und den Fokus des Elements Bei einer eingebetteten Seite überprüfen Sie den Übergang zwischen Baum und Szene separat.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Änderungen überprüfen**

Finden Sie das Feld durch UI Automation und führen Sie die Fokusaktion aus.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Lebenszyklus, Aktivierung und MSIX

Aktivieren von offenen und geschlossenen Instanzen, Registrieren Sie das Protokoll in der gewählten Liefermethode und überprüfen Sie die Version des Pakets.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Änderungen überprüfen**

Öffnen Sie einen Link für beide Zustände des Prozesses und überprüfen Sie dann das Update.

8,662 GitHub · WinUI-Sterne ab 2026-12-04. [Indikatorquelle](https://github.com/microsoft/microsoft-ui-xaml)

## Vergleich mit FFCrate

### Interface und OS

#### `WinUI / Windows App SDK`

WinUI 3 bietet native Windows-Steuerelemente und Windows App SDK-Integration.

[Projektdokumentation](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate implementiert einen gemeinsamen Rust-Baum für macOS, Windows, iOS, Android und Web. Windows-Host verbindet Fenster, MSIX, Aktivierung und UI-Automatisierung mit der Szene.

[FFCrate-Dokumentation](/de/libraries/desktop/)

### Versorgung und externe Aktivierung

#### `WinUI / Windows App SDK`

Die Windows App SDK bietet Aktivierungsmechanismen und verbindet sie mit der Identität des Pakets.

[Projektdokumentation](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

Mit FFCrate kann ein Modell Fensterbefehle ausführen, Deep Link empfangen und Zielfreigabedaten empfangen. Die Systemeinstellungen verbleiben im Windows-Manifest.

[FFCrate-Dokumentation](/de/api/#ffcrate-share)

## Ursprüngliches Verhalten erfassen

Finden Sie XAML-Inseln, benutzerdefinierte Vorlagen, AppInstance, MSIX-Aktivierung, WindowId und Steuerelemente, die über die UIA verfügbar sind.

## Ansicht portieren

Verschieben Sie das Fenster und die Basisbefehle in Application/Scene. Überprüfen Sie bei vorhandenen nativen Oberflächen nach Embedded und Ereignisübertragung vom HWND-Besitzer.

## Daten und Host

Behalten Sie die Paketidentität und das Datenformat bei, verschieben Sie Aktivierungen und Share Target zusammen mit den manifesten und semantischen Rollen des FFCrate-Baums.

## Beide Versionen vergleichen

Führen Sie das MSIX-Update aus, öffnen Sie es aus dem Share Sheet, fokussieren Sie den Narrator, verschiedene DPIs und starten Sie eine zweite Instanz.

[Projektdokumentation](https://learn.microsoft.com/en-us/windows/apps/winui/)

## Bibliotheken und Werkzeuge

- [SQLite](/de/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/de/migrate/winui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/de/migrate/winui/community-toolkit/index.md)
- [Windows Community Toolkit](/de/migrate/winui/winui-community-toolkit/index.md)
- [Microsoft Edge WebView2](/de/migrate/winui/webview2/index.md)
