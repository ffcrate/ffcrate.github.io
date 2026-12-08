# Objective-C → FFCrate

Portiere die Ansicht eines UIKit-Controllers und belasse Lebenszyklus-Callbacks beim nativen Host.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `UIView, NSView, IBOutlet` | Node, Scene, Action IDs |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | Ansicht, Unterkünfte, Viewport |
| `UIViewController, NSViewController, NSObject` | Eingebettete Fensterbefehle, getippte Nutzlast |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db oder Store, versionierte Importe |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Hierarchie von Fenstern, Ansicht und Bedienelementen

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### Delegierte, KVO und Host Calls

Entfernen Sie bekannte Ziele/Aktionen für Szenenereignisse, externe KVOs für Revisionen und bereinigte Aufnahmen; Entfernen Sie die Überwachung, wenn Sie nicht angeschlossen sind.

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

Entfernen Sie den Container zweimal und überprüfen Sie ein Update auf Benachrichtigung.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Auto-Layout und Messpunkte

Beseitigen Sie die Einschränkungen für mehrere Fenstergrößen, drücken Sie die Hauptachse, die Mindestgröße und die Überlaufregel aus.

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

Überprüfen Sie die beiden Gebietsschemata, die lange Signatur und die geänderte Skala.

[Referenz zum Beispiel](/de/libraries/layout/)

### Einbettung, Delegierte und native Daten

Speichern Sie den ObjC-Container über der eingebetteten Szene, erfassen Sie den Besitz der Zeiger und die Datenübersetzung an der Grenze und erlauben Sie Befehle für einen bekannten Satz.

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

Senden Sie einen korrekten und unbekannten Rückruf, überprüfen Sie die Schließung des Eigentümers.

### NSManagedObject und Dateiexport

Dekodieren Sie den alten Typ auf der ObjC-Seite und bereiten Sie einen neutralen Export von Werten und Versionen vor.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Änderungen überprüfen**

Überprüfen Sie eine unbekannte Version, fehlender Schlüssel und importieren Sie nach einem Absturz erneut.

## Vergleich mit FFCrate

### Szene innerhalb der App

#### `Objective-C`

UIKit und AppKit besitzen native Fenster, Einsendungen und Delegierte.

[Projektdokumentation](https://developer.apple.com/documentation/uikit)

#### FFCrate

Embedded ermöglicht es Ihnen, eine Rust-Szene auf einer Oberfläche zu platzieren, die von einer vorhandenen Anwendung gesteuert wird.Der Delegate besitzt weiterhin das Fenster, und die Ereignisse in der Szene werden eingegeben.

[FFCrate-Dokumentation](/de/api/#ffcrate-brownfield)

### Daten- und System-APIs

#### `Objective-C`

Objective-C-Objekte übertragen Ergebnisse durch Delegierte und Vervollständigungsblöcke.

[Projektdokumentation](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

FFCrate kann Systemanforderungen an die native Ebene hinterlassen und vorgefertigte Werte an das gemeinsame Modell senden, der gleiche Domänencode wird in anderen Hosts verwendet.

[FFCrate-Dokumentation](/de/api/#ffcrate-system)

## Ursprüngliches Verhalten erfassen

Finden Sie Besitzer von UIViewController/NSWindow, ARC-Balance, Delegaten, Selektor/KVO-Ketten und Hintergrundvervollständigungsblöcken.

## Ansicht portieren

Lassen Sie die Host-Navigation auf dem Piloten und verbinden Sie das Embedded mit der kontrollierten Oberfläche nach Überprüfung des FFI. Die Delegierten der gedrückten Elemente stellen sich als Aktion vor, der Bildschirm als Szene.

## Daten und Host

Konvertieren von NSString/NSData in UTF-8 und Clear-Life-Puffer. Alle Rückrufe von NSURLSession- und Core-Data-Hintergründen geben Warteschlangen an den Eigentümer zurück.

## Beide Versionen vergleichen

Überprüfen Sie nach dem Schließen auf NSNotification, System-Input-Abfangen, VoiceOver, Controller-Wiedererstellung und keine Überbrückungslecks.

[Projektdokumentation](https://developer.apple.com/documentation/uikit)

## Bibliotheken und Werkzeuge

- [Alamofeuer](/de/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/de/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/de/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/de/migrate/objective-c/appkit/index.md)
- [AVFoundation](/de/migrate/objective-c/avfoundation/index.md)
- [Kerndaten](/de/migrate/objective-c/core-data/index.md)
- [Metal](/de/migrate/objective-c/metal/index.md)
- [UIKit](/de/migrate/objective-c/uikit/index.md)
- [URLSession](/de/migrate/objective-c/urlsession/index.md)
