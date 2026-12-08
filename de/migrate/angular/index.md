# Winkel → FFCrate

Portiere eine Route mit ihren Formularen und erhalte die Lebensdauer der Dienste ihres Injectors.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Component, @if, @for, ng-content` | view!, Rust -types, children Node |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | HTTP-Port, Request ID, externe Bilder |
| `FormControl, FormGroup, ControlValueAccessor` | Feld, Rust Formularmodell, ActionKind:::Change |
| `RouterOutlet, CanActivate, Resolve` | file_routes!, LayoutMatch, Check an der Grenze |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Komponenten, Vorlage und projizierter Inhalt

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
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

### Signale und Datenverarbeitung

Angular verfolgt die Messwerte des Signals. Für den FFCrate-Cache geben Sie die Abhängigkeiten explizit an; synchronisieren Sie mit der Ressource im Effekt nach dem Commit.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Änderungen überprüfen**

Ersetzen Sie eine Eingabe und überprüfen Sie nur die Anzahl, die Sie benötigen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Services, Injection und Areas

Passen Sie das Injektions-Token einem Rust-Typ oder einem Treit an. Machen Sie die App-Abhängigkeiten einmalig, definieren Sie die Test-Abhängigkeiten im Szenenbereich neu.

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

Öffnen Sie zwei Bereiche mit unterschiedlichen Bestellquellen und vergleichen Sie die Ergebnisse.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Observable, HTTP und Antworten

Transferabhängigkeit von der letzten Anfrage getrennt von der Stornierung des Transports. Model akzeptiert nur die übereinstimmende ID. Abonnements und Dispose verbleiben in der Verantwortung des Adapters.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Änderungen überprüfen**

Die Antwort auf die alte Abfrage sollte zuletzt kommen und ein neues Ergebnis hinterlassen.

### Reaktive Formulare und Validatoren

Behalten Sie schmutzige, berührte und Serverfehler im Modell, wenn sie das Verhalten des Formulars ändern. Zerlegen Sie den numerischen Wert bei der Überprüfung und speichern Sie den eingegebenen Text.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Änderungen überprüfen**

Fehlereingabe sollte nicht gesendet werden, Reset Reset setzt Entwurf und Fehler zurück.

### Outlet, Wächter, auflösen

Verknüpfen Sie das allgemeine Layout mit dem Dateiroutenzweig, speichern Sie den Datenschutz auf dem Server und konfigurieren Sie die Anzeige der öffentlichen und privaten Seiten separat.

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

Vergleichen Sie direkte Anfrage ohne Sitzung, Rückkehr nach dem Login und 404.

### CDK Overlay und Focus

Ersetzen Sie die Konfiguration des Layers durch die Daten und den Fokus der Szene, übertragen Sie die Abhängigkeiten eines bestimmten Dialogs durch Requisiten oder Kontext.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Änderungen überprüfen**

Flucht schließen und Fokus zum öffnenden Button zurückgeben.

[Referenz zum Beispiel](/de/libraries/layers/)

101.717 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/angular/angular)

## Vergleich mit FFCrate

### Abhängigkeitsmanagement

#### `Angular`

Angular verwendet hierarchische Injektoren und Anbieter für Anwendungsabhängigkeiten und Komponentenbäume.

[Projektdokumentation](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

Dienste erstellen getippte Bereiche mit Override: Eine Repository-Schnittstelle kann durch eine Testimplementierung ersetzt und auf verschiedenen Hosts verwendet werden.

[FFCrate-Dokumentation](/de/guides/architecture/)

### Kennzeichnungen und Entwicklungen

#### `Angular`

Winkelvorlagen verbinden Eingänge, Ausgänge und Signale mit dem DOM.

[Projektdokumentation](https://angular.dev/guide/templates)

#### FFCrate

view! baut Node aus Compiler-testbaren Eigenschaften. Events durchlaufen einen einzigen Scene-Vertrag, der in Testkit ausgeführt werden kann.

[FFCrate-Dokumentation](/de/libraries/macros/)

## Ursprüngliches Verhalten erfassen

Bestandsbestandskomponenten, Abhängigkeiten im Injektor, Routenschutz, Validatoren und RxJS-Operatoren für eine einzelne Route.

## Ansicht portieren

Übertragen Sie die Vorlage und die Host-Hörer zur Ansicht!, geben Sie die Formulare und allgemeinen Widgets oder Funktionen in Direktiven ein. Verwenden Sie Scene oder ComponentScene für Ihren Lebenszyklus.

## Daten und Host

Verbinden Sie Ihre Rust-Dienste über Services::scope oder Argumente. Beschreiben Sie die Abbruch-/Zusammenführungssemantik für Streams und füttern Sie die Bilder in die Szene. Nehmen Sie die SSR-Injektionen des Servers aus Holz.

## Beide Versionen vergleichen

Überprüfen Sie die beiden verschachtelten Bereiche, die Zerstörung von Abonnements, die async-Validierung, die Routensicherheit und die semantische Reihenfolge der Tastatur.

[Projektdokumentation](https://angular.dev/guide/di)

## Bibliotheken und Werkzeuge

- [Playwright](/de/migrate/angular/playwright/index.md)
- [Tailwind CSS](/de/migrate/angular/tailwind/index.md)
- [Zod](/de/migrate/angular/zod/index.md)
- [RxJS](/de/migrate/angular/rxjs/index.md)
- [Winkelmaterial/CDK](/de/migrate/angular/angular-material/index.md)
- [NgRx](/de/migrate/angular/ngrx/index.md)
- [ngx-translate](/de/migrate/angular/ngx-translate/index.md)
- [Winkelrouter](/de/migrate/angular/angular-router/index.md)
