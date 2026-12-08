# Ionisch / Kondensator → FFCrate

Portiere eine Ionic-Seite und ordne Capacitor-Aufrufe den verfügbaren Gerätediensten zu.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | NavigationStack, file_routes!, Tab-Modell |
| `Capacitor plugins, registerPlugin` | Anfrage/Antwort, Plattformadapter |
| `Capacitor webDir, service worker` | FFCrate Web, Export und Offline Cash |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Ionische Komponenten und Ereignisse

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**Änderungen überprüfen**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### IonRouterOutlet, Tabs und Back

Entfernen Sie die Regeln zum Speichern des Stapels jeder Registerkarte und Hardware Zurück. Externe URLs zerlegen sich unabhängig von der Registerkarte.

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

Gehen Sie zurück zum zuvor geöffneten Tab und überprüfen Sie, ob der Entwurf und die Historie erhalten bleiben.

[Referenz zum Beispiel](/de/libraries/routing/)

### Capacitor und Native Operations

Vergleichen Sie die Methoden des Plugins mit den Ziel-Hosts und Berechtigungen, speichern Sie Ihre Bridge als Anwendung für den Host, wenn sich die Operation nicht im Kernel befindet.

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

Überprüfen Sie den Start im Browser ohne das native Plugin und auf dem Gerät damit.

### PWA, Web Assets und Offline

Separate SSR, Offline-Ressourcen und native Shell-Konfiguration. Der Offline-Test sollte mit der erfolgreichen Installation der richtigen Version von Ressourcen beginnen.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Führen Sie die Homepage aus, öffnen Sie sie offline erneut und prüfen Sie die Autorisierung, wenn Sie das Netzwerk zurückgeben.

[Referenz zum Beispiel](/de/libraries/web/)

52.788 GitHub · Ionic Framework Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ionic-team/ionic-framework)

## Vergleich mit FFCrate

### Schnittstelle zu mobilen Hosts

#### `Ionic / Capacitor`

Ionic verwendet Webkomponenten und CSS in einem Browser oder einer Hybridanwendung.

[Projektdokumentation](https://ionicframework.com/docs)

#### FFCrate

FFCrate gibt dem Browser einen semantischen DOM-Baum, und native hostet eine gemeinsame Rust-Szene für Canvas, lokale Eingaben und Fenster.

[FFCrate-Dokumentation](/de/libraries/core/)

### Systemsteckdosen

#### `Ionic / Capacitor`

Capacitor bietet Webcode-Zugriff auf System-APIs über Host-Plugins.

[Projektdokumentation](https://capacitorjs.com/docs)

#### FFCrate

FFCrate bietet Rust-Typen für Auflösungen, Medien und Lebenszyklusereignisse. Build-Systeme überprüfen die erforderlichen Manifesteinträge für jedes Betriebssystem.

[FFCrate-Dokumentation](/de/api/#ffcrate-system)

## Ursprüngliches Verhalten erfassen

Unplug-Plugins, Routing/Outlet, Safe Area, Schema-URLs und Verwendung von CSS Shadow DOM. Beachten Sie, welche Funktionen von WebView abhängen.

## Ansicht portieren

Ionische Elemente in Ansicht, Felder, Portale und Stapel einfügen. Externes HTML in WebView lassen, falls erforderlich, beim Vergleichen aufzeichnen, verschachtelte Bereiche scrollen und entkommen/zurück.

## Daten und Host

Übersetzen Sie Abfragen von JS-Versprechen an das FFCrate-Modul oder -Adapter an die Plattform und prüfen Sie die Rechte und Arten von Ergebnissen.

## Beide Versionen vergleichen

Überprüfen Sie auf iOS / Android die Tastatur, kehren Sie von der Kamera zurück, Link/Intent und Berechtigungen. im Web, SSR und Sichtbarkeit der Form nach dem Reinigen des Cache.

[Projektdokumentation](https://ionicframework.com/docs)

## Bibliotheken und Werkzeuge

- [Tailwind CSS](/de/migrate/ionic/tailwind/index.md)
- [Reaktionsrouter](/de/migrate/ionic/react-router/index.md)
- [Kondensator](/de/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/de/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/de/migrate/ionic/expo-file-system/index.md)
- [Winkelrouter](/de/migrate/ionic/angular-router/index.md)
- [Expo-Kamera](/de/migrate/ionic/expo-camera/index.md)
