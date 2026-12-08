# .NET MAUI → FFCrate

Portiere eine Shell-Route mit Seitenparametern, Befehlen und Plattformberechtigungen.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | Dienstleistungen, externes Geschäft |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### XAML, Bindungen und Befehle

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```xaml
<VerticalStackLayout xmlns="http://schemas.microsoft.com/dotnet/2021/maui">
  <Label Text="{Binding Count, StringFormat='Count {0}'}" />
  <Button Text="Add" Command="{Binding AddCommand}" />
  <Button Text="Reset" Command="{Binding ResetCommand}" />
</VerticalStackLayout>
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**Änderungen überprüfen**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Shell, Tabs und URIs

Speichern von Historie und Shell-Einstellungen. Tabs werden durch den Zustand der Anwendung und einen eigenen Navigationsbereich dargestellt.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Änderungen überprüfen**

Öffnen Sie den URI direkt und wiederholen Sie ihn wieder von der Registerkarte.

### DI und gemeldete Eigenschaften

Legen Sie den Porttyp und den Lebensbereich fest, reduzieren Sie die allgemeinen ViewModel-Aufrufe auf die üblichen Rust-Typen.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Änderungen überprüfen**

Ersetzen Sie den Dienst durch einen Test, überprüfen Sie die Sichtbarkeit der Bindung in der Schicht.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Handler, Berechtigungen und Lebenszyklus

Übertragen Sie nur die von der Anwendung verwendeten Methoden, um zu verweigern und vom Hintergrund zurückzukehren, machen Sie separate beobachtbare Übergänge.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Änderungen überprüfen**

Überprüfen Sie die Operationsanforderung auf zwei Hosts und kehren Sie von den Systemeinstellungen zurück.

23.319 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/dotnet/maui)

## Vergleich mit FFCrate

### Allgemeine Darstellung

#### `.NET MAUI`

.NET MAUI verwendet gängige XAML/C#-Steuerelemente und Plattformhandler.

[Projektdokumentation](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate unterstützt JSX-ähnliches Rust-Markup für Canvas und DOM. Hosts verwenden System-APIs, und Frachtpakete werden entsprechend den gewünschten Fähigkeiten ausgewählt.

[FFCrate-Dokumentation](/de/libraries/core/)

### Routen und Systemereignisse

#### `.NET MAUI`

MAUI Shell verbindet Übergänge mit URIs, Stacks, Tabs und Panels.

[Projektdokumentation](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

NavigationStack FFCrate speichert den Status jedes Routendatensatzes. Tiefe Links durchlaufen eine getippte Route und können warten, bis der Benutzer eintritt.

[FFCrate-Dokumentation](/de/libraries/routing/)

## Ursprüngliches Verhalten erfassen

XAML-Layout, Handler, BindableProperty, Shell-Routen und registrierte Dienste entfernen und bedingte Ziele separat auflisten.

## Ansicht portieren

XAML in Node und Style Rollen übertragen. Befehle in Aktion, Bindungen an explizite Requisiten und Snapshots, Shell zu Stacks. Systemfunktionen für Host-Schnittstellen.

## Daten und Host

Hinterlasse das Backend .NET oder implementiere denselben HTTP-Vertrag. Teilen Sie für Einstellungen/SecureStorage freigegebene Schlüssel, Datenbanken und Geheimnisse, indem Sie die Update-Regeln unterschreiben.

## Beide Versionen vergleichen

Überprüfen Sie den Eintrag mit Tastatur, Aufgabenaktivierung, Wiederaufnahme, Stapeltiefe auf Zurück und installieren Sie die App mit der vorherigen Version.

[Projektdokumentation](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## Bibliotheken und Werkzeuge

- [SQLite](/de/migrate/maui/sqlite/index.md)
- [WinUI / Windows App SDK](/de/migrate/maui/winui/index.md)
- [SkiaSharp](/de/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/de/migrate/maui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/de/migrate/maui/community-toolkit/index.md)
- [.NET MAUI Shell](/de/migrate/maui/maui-shell/index.md)
