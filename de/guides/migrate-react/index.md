# Migration aus React

Portiere eine durchsuchbare Liste aus React und vergleiche beide Ansichten mit denselben Daten und Aktionen.

## Verhalten der Route erfassen {#start-with-the-route-behavior}

Führe `ffcrate-agent migrate` aus, um die Quellabhängigkeiten aufzulisten und einen separaten Prototyp aus unterstütztem JSX zu erzeugen. Lies den Bericht, bevor du eigene Handler und Dienste portierst. [Migration CLI](/de/migrate/tool/)

Wähle eine Route und halte URL, Komponente, API-Aufruf und Rückweg fest. Speichere Beispielantworten für Laden, Treffer, leere Ergebnisse und Fehler. Lege fest, wann ein neuer Besuch mit leerem Filter startet und wann Zurück den vorherigen Filter wiederherstellt.

| Aufzeichnung | Beispiel für die Auftragsliste |
| --- | --- |
| Eingang | Öffnen Sie `/orders/` über einen Menülink und direkt über URL |
| Daten | Vertrag mit gleicher Liste und Fixtures, einschließlich einer leeren Antwort und eines Fehlers |
| Staat | Behalten Sie den aktuellen Filter bei der Rückkehr aus Details. Öffnen Sie eine neue Listeninstanz mit einem leeren Filter. |
| Überprüfung | Geben Sie `summary` ein, öffnen Sie die einzige Übereinstimmung und geben Sie zurück. Überprüfen Sie Tastatur, Fokus und leere Ergebnisse. |
| Rollout | Senden Sie eine Route an den neuen Host mit einem Fallback zur ursprünglichen App. |

Behalte für den Piloten API und Anmeldung bei. Leite im Web nur diese URL an den neuen Host. React und FFCrate behalten getrennte Wurzeln. [Schrittweise Migration in Next.js](https://nextjs.org/docs/app/guides/migrating/from-vite)

Starte in React Native einen separaten Prototyp oder bette die Szene über `ffcrate-brownfield::Embedded` ein. Der Host stellt die Oberfläche bereit und leitet Eingaben und Befehle weiter. Prüfe Tastatur, Berührung und Lebenszyklus auf beiden Zielplattformen. [FFCrate Brownfield](/de/api/#ffcrate-brownfield)

## React-APIs zuordnen {#map-the-code}

Speichere die Suchanfrage und die ursprüngliche Liste. Berechne beim Rendern daraus sichtbare Zeilen und Anzahl. [Denken im Reagieren](https://react.dev/learn/thinking-in-react) · [Abgeleitete Werte in React](https://react.dev/learn/you-might-not-need-an-effect)

| Reaktion | FFCrate |
| --- | --- |
| JSX und Props | Schreibe `view!` und setze Rust-Ausdrücke in geschweifte Klammern. |
| `useState` und `useReducer` | Verwendung `let value = use_state(initializer)` in `#[component]` for a local value and `Scene::update` for transitions that belong to the screen. |
| `useMemo` und `useEffect` | Cache an expensive calculation with `let result = use_memo(dependencies, compute)`. Subscribe with a `use_effect(dependencies, setup)` statement and return cleanup. |
| `useContext` und externe Stores | Verwende `Context<T>` im Baum, `Services` für Adapter und `use_sync_external_store` für Snapshots des Stores. |
| Referenzen und `useImperativeHandle` | Verwende `use_ref` für veränderliche Daten, `ElementRef` für Knotenbefehle und `ImperativeRef` für eine Kind-API. |
| React Router, Next.js und Expo Router | Kompiliere die Routentabelle mit `file_routes!` und halte den Zustand jedes Besuchs in `NavigationStack`. Portiere Loader und Anmeldung separat. |
| `Suspense` und Datenabruf | Put the loading view in `<Suspense fallback={…}>` and call `resource.read()?` inside its child. Keep each reply tied to the resource for its request. |
| CSS, Tailwind und native Ansichten | Verwende typisierte Props und geprüfte Klassen. Teste Fokus und Plattformintegration auf jedem Host. |

Verwende die Datensatz-ID für eine Zeile und einen eigenen Schlüssel für den Besuch eines Bildschirms. Dieser Besuchsschlüssel entscheidet, ob ein Entwurf beim Zurückgehen zur vorhandenen Instanz gehört. [React State Conservation](https://react.dev/learn/preserving-and-resetting-state) · [FFCrate Zustand und Auswirkungen](/de/guides/hooks/)

## Portieren Sie den Orderfilter

Die React-Version nimmt Bestelldaten entgegen und speichert die Suche im Komponentenzustand. Jede Zeile verwendet die Datensatz-ID als Schlüssel.

```tsx
import { useState } from "react";

type Order = { id: number; title: string };

export function Orders({ orders }: { orders: Order[] }) {
  const [query, setQuery] = useState("");
  const needle = query.trim().toLowerCase();
  const visible = orders.filter(({ title }) => title.toLowerCase().includes(needle));

  return (
    <section>
      <label>
        Find orders
        <input value={query} onChange={(event) => setQuery(event.target.value)} />
      </label>
      <p>{visible.length} of {orders.length} orders</p>
      {visible.length === 0 ? (
        <p>No matching orders</p>
      ) : (
        <ul>{visible.map((order) => <li key={order.id}>{order.title}</li>)}</ul>
      )}
    </section>
  );
}
```

In der Rust-Version sendet das Feld `ActionKind::Change`. `Scene::update` speichert die Suche und `Scene::view` filtert die Zeilen. Der Feldschlüssel bleibt bei der Eingabe gleich.

```rust
use ffcrate::{
    Action, ActionKind, Model, Node, Scene, View, WindowCommand, WindowSpec,
    desktop::Application, view,
};

const QUERY: &str = "orders.query";
const QUERY_FIELD: u64 = 20;
const QUERY_CHANGED: u64 = 21;

struct Order {
    id: u64,
    title: &'static str,
}

const ORDERS: &[Order] = &[
    Order { id: 501, title: "Review the design" },
    Order { id: 502, title: "Check the draft" },
    Order { id: 503, title: "Prepare the summary" },
];

struct OrderList;

impl Scene for OrderList {
    fn view(&self, model: &Model, _: &View) -> Node {
        let query = model.get(QUERY);
        let needle = query.trim().to_lowercase();
        let visible: Vec<_> = ORDERS.iter()
            .filter(|order| order.title.to_lowercase().contains(&needle))
            .collect();
        let summary = format!("{} of {} orders", visible.len(), ORDERS.len());
        let rows = if visible.is_empty() {
            view! { <Text text="No matching orders" /> }
        } else {
            let items: Vec<_> = visible.into_iter().map(|order| {
                view! { <Text key={order.id} text={order.title} /> }
            }).collect();
            view! { <View gap={6.0}>{items}</View> }
        };

        view! {
            <View class="p-6 gap-3 bg-canvas">
                <Field key={QUERY_FIELD} action={QUERY_CHANGED} label="Find orders" value={query} />
                <Text text={summary}/>
                {rows}
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        if action.id == QUERY_CHANGED && action.kind == ActionKind::Change {
            model.set(QUERY, action.value.as_str());
        }
    }
}

fn main() -> Result<(), String> {
    Application::new(OrderList).run(WindowSpec::new("Orders", "orders", 480, 320))
}
```

Das Rust-Beispiel im Repository läuft auf macOS und Windows mit den Cargo-Standardfeatures. Starte es aus dem FFCrate-Repository.

```sh
cargo run --locked --offline --example order_filter
```

Ohne Suchanfrage siehst du alle drei Bestellungen. `summary` findet Prepare the summary und `123` zeigt das leere Ergebnis. Sind mehrere Listen gleichzeitig offen, speichere die Suche unter Fenster- und Besuchsschlüssel. Soll ein geteilter Link sie wiederherstellen, lege sie in die URL.

## Überprüfen Sie die neue Route vor dem Rollout

Führe beide Versionen mit denselben Antworten aus. Tippe mit der Tastatur, speichere einen Entwurf, öffne Details und gehe zurück. Spiele mit `ffcrate-testkit` die Szenenschritte nach und prüfe zugängliche Namen und Aktionen. Wiederhole den Ablauf in einem echten Fenster. [FFCrate Testkit](/de/api/#ffcrate-testkit) · [UI von der CLI überprüfen](/de/agents/#verify)

Öffne im Browser die SSR-URL direkt. Prüfe, ob die erste Wasm-Ansicht dieselben Daten und Schlüssel wie das HTML nutzt. Teste Neuladen, Zurück und die Offline-Route. Bei geänderter Origin prüfe Anmeldung und Entwürfe auf dieser Origin. [Web und statischer Export](/de/guides/web/) · [Hydratation des Reaktions](https://react.dev/reference/react-dom/client/hydrateRoot)

Prüfe mobil Systemtastatur, Berechtigungsabfragen, Start über Deep Link und Android-Zurück. Teste auf dem Desktop Fokus, Tastenkürzel und Fensteraktionen.

Schalte die Route um, wenn Direkteinstieg und Hauptablauf auf jedem Ziel funktionieren. Prüfe vor dem Rollback, ob der alte Build die gespeicherten Daten des neuen lesen kann. [Projektstruktur](/de/guides/project-structure/)
