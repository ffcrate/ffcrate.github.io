# Flitter FFCrate

Portiere einen Widget-Ablauf und vergleiche Layout, Fokus und Routenzustand mit der Flutter-App.

## Migration examples

- [Generate the next word pair](/de/migrate/flutter/word-pair/index.md)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Widget-Eingaben und Kinder

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
  );
}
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

### Größenbeschränkungen, Flex und Grid

Miss die Layouts, die du in Flutter nutzt. Setze Grenzen, Flex-Wachstum, Schrumpfen und Umbruch an `View` und vergleiche, wie die Kinder hineinpassen.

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

Vergleiche eine lange Beschriftung in einer Zeile bei 320 und 1024 logischen Pixeln Breite.

[Referenz zum Beispiel](/de/libraries/layout/)

### Komponentenzustand und Cleanup

Speichere Zustand mit `use_state` in einem benannten Slot. Richte Abonnements in `use_effect` ein und gib einen Cleanup für Ressourcen zurück, die Flutter in `dispose` freigibt.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Änderungen überprüfen**

Öffne zwei Instanzen. Ändere einen Wert und schließe beide. Prüfe getrennten Zustand und das Ende beider Abonnements.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Textbearbeitung und Fokus

Halte den Textentwurf vom gespeicherten Modellwert getrennt. Sende Fokus- und Auswahlbefehle über `ElementRef` an das Feld.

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

Versetze den Fokus per Button, markiere Text und teste die Bearbeitungsbefehle des Hosts.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Scrollen und lange Listen

Wähle einen Scrollcontainer und eine Strategie für die Zeilenhöhen. Erhalte beim Nachladen den sichtbaren Datensatz. Portiere benötigtes Sliver-Verhalten gezielt.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Änderungen überprüfen**

Lade eine weitere Seite, verlasse die Liste und kehre zurück. Prüfe, ob der richtige Datensatz und Scrolloffset wiederhergestellt werden.

[Referenz zum Beispiel](/de/components/virtual-rows/)

### Navigation und Zustandswiederherstellung

Gib jedem Stack-Eintrag seinen eigenen Zustand. Behandle System-Zurück, ungespeicherte Entwürfe und Rückgabewerte geschlossener Bildschirme im Navigationsmodell.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Änderungen überprüfen**

Öffne dasselbe Element zweimal und ändere beide Entwürfe. Schließe den oberen Bildschirm und prüfe, ob der erste seinen Entwurf behält.

[Referenz zum Beispiel](/de/libraries/routing/)

### Asynchrone Ergebnisse und Streams

Bilde wartende Requests, Erfolg und Fehler explizit ab. Stelle für einen Änderungsstrom einen aktuellen Snapshot und ein kündbares Abonnement bereit.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Änderungen überprüfen**

Rendere Laden, Erfolg und Fehler. Wechsle vor der Antwort den Bildschirm und prüfe, ob die Antwort die nächste Ansicht unverändert lässt.

### Plugins und Barrierefreiheit

Liste Requests, Antworten und Berechtigungen jedes Plugins auf. Setze zugängliche Namen, Rollen und Aktionen an Szenenknoten und prüfe die Host-Bridge auf dem Zielgerät.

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

Verweigere eine Berechtigung und prüfe die Oberfläche. Finde und aktiviere das Steuerelement mit einem Screenreader.

181.582 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/flutter/flutter)

## Vergleich mit FFCrate

### Bildschirm und Output

#### `Flutter`

Flutter baut Bildschirme aus Dart-Widgets. Element- und RenderObject-Baum steuern Layout und Zeichnen im Flutter-Renderer.

[Projektdokumentation](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

FFCrate baut den Knotenbaum in Rust. Native Hosts zeichnen ihn über Canvas. Der Web-Host rendert semantisches HTML und aktualisiert aus Wasm das DOM.

[FFCrate-Dokumentation](/de/libraries/web/)

### Arbeiten mit der Plattform

#### `Flutter`

Das Flutter-Plugin überträgt Anrufe an den Host über Plattformkanäle oder FFI.

[Projektdokumentation](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate liefert Plattform Rust-APIs für Dateien, Fenster, Medien und Systemereignisse im First-Party-Cargo-Graphen.

[FFCrate-Dokumentation](/de/api/)

### Bildschirmwiederherstellung

#### `Flutter`

Flutter verwendet Schlüssel und Wiederherstellungsmechanismen, um den UI-Zustand zu speichern.

[Projektdokumentation](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

In NavigationStack FFCrate hat jeder Datensatz seinen eigenen Schlüssel, Entwurf, Eingabeverlauf und Bildlaufposition.

[FFCrate-Dokumentation](/de/components/navigation-stack/)

## Ursprüngliches Verhalten erfassen

Wählen Sie einen Bildschirm mit StatefulWidget, Liste, Formular und Plugin. WidgetKey, Wiederherstellungs-ID, Navigator und Plattformkanäle sperren.

## Ansicht portieren

Bereitstellen von build() für Node, View und Pressable. Belassen Sie einen Zustand in Szene/Komponentenszene. Messen Sie Einschränkungen, Flex, sicheren Bereich, Semantik und konzentrieren Sie sich auf jeden Host.

## Daten und Host

Extrahieren Sie Regeln aus Dart und übertragen Sie Eingaben und Ergebnisse zu Rust .Einvernehmen Sie sich auf die Grenzen des Datenbesitzers und des Plattformadapters, bevor Sie MethodChannel entfernen.

## Beide Versionen vergleichen

Vergleichen Sie den ersten Frame, Scrollen und Text mit der vergrößerten Schriftskala, kehren Sie zum Bildschirm zurück und stellen Sie den Entwurf nach dem Neustart wieder her.

[Projektdokumentation](https://docs.flutter.dev/resources/architectural-overview)

## Bibliotheken und Werkzeuge

- [Lottie](/de/migrate/flutter/lottie/index.md)
- [Dio](/de/migrate/flutter/dio/index.md)
- [Bloc / flutter_bloc](/de/migrate/flutter/flutter-bloc/index.md)
- [Flutterfeuer/Feuerbasis](/de/migrate/flutter/flutter-firebase/index.md)
- [Riverpod](/de/migrate/flutter/riverpod/index.md)
- [Anbieter/ChangeNotifier](/de/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/de/migrate/flutter/flutter-hooks/index.md)
- [Drift](/de/migrate/flutter/drift/index.md)
- [Gefriergut](/de/migrate/flutter/freezed/index.md)
- [permission_handler](/de/migrate/flutter/flutter-permission-handler/index.md)
- [Riefen](/de/migrate/flutter/rive/index.md)
- [flutter_test / integration_test](/de/migrate/flutter/flutter-test/index.md)
- [go_router](/de/migrate/flutter/go-router/index.md)
- [shared_preferences](/de/migrate/flutter/shared-preferences/index.md)
- [video_player](/de/migrate/flutter/flutter-video/index.md)
