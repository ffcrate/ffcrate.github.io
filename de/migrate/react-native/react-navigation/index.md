# Reagieren Navigation → FFCrate

Bibliothek · Teilabdeckung

24.529 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/react-navigation/react-navigation)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `navigation.push, navigation.goBack` | `NavigationStack::push, NavigationStack::pop` |
| `linking, getStateFromPath, beforeRemove` | DeepLinks, Erkennen und Zurück Politik |
| `BottomTabs, Drawer, nested navigator` | Tab-Modell |

## Funktion portieren

Passen Sie den Bildschirmnamen und seinen Instanzschlüssel, Einstellungen, verschachtelte Stapel / Registerkarte und tiefe Links an. Um den Stapel zu navigieren, speichern Sie die Daten jedes Datensatzes in NavigationStack.

### Open Details and return

The official lesson uses push to create another Details entry and goBack to return one step. Load a named `NavigationStack` for the current window, then render the active entry. The app supplies the header, platform Back binding and transitions. [React Navigation · Moving between screens](https://reactnavigation.org/docs/navigating/)

```tsx
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
import type { NativeStackScreenProps } from "@react-navigation/native-stack";
import { Button, Text, View } from "react-native";

type Routes = { Home: undefined; Details: undefined };
const Stack = createNativeStackNavigator<Routes>();

function Home({ navigation }: NativeStackScreenProps<Routes, "Home">) {
  return <Button title="Open Details" onPress={() => navigation.push("Details")} />;
}

function Details({ navigation }: NativeStackScreenProps<Routes, "Details">) {
  return <View>
    <Text>Details</Text>
    <Button title="Open Details again" onPress={() => navigation.push("Details")} />
    <Button title="Go back" onPress={() => navigation.goBack()} />
  </View>;
}

export function StackTutorial() {
  return <NavigationContainer>
    <Stack.Navigator>
      <Stack.Screen name="Home" component={Home} />
      <Stack.Screen name="Details" component={Details} />
    </Stack.Navigator>
  </NavigationContainer>;
}
```

`push_details.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn routes(cx: &mut Scope<'_>) -> Node {
    let mut stack = NavigationStack::load(cx.model(), cx.window(), "tutorial", "/");
    let open = on_press(|e| {
        stack.push(e.model, "/details");
    });
    let back = on_press(|e| {
        stack.pop(e.model);
    });
    stack.render(|page| match page.route() {
        "/details" => view! {
            <View class="gap-2">
                <Heading level={1} text="Details"/>
                <Button action={open} label="Open Details again"/>
                <Button action={back} label="Go back"/>
            </View>
        },
        _ => view! { <Button action={open} label="Open Details"/> },
    })
}
```

**Änderungen überprüfen**

Open Details twice and go back twice. Verify that the first Back reveals the previous Details entry and the second returns home.

### Verbindung, Schutz und Rücken

Anwenden eines einzigen Inbound-Link-Schemas zur Überprüfung von Parametern, Klarstellung der Hardware-Zurück-Richtlinie für das modale Fenster und die Tastatur.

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

Spielen Sie den kalten Eingang, dann Zurück mit geöffneter Tastatur.

### Tabs, Schubladen und geschachtelte Stapel

Identifizieren Sie, wer die Historie der Registerkarte hat und wann sie zurückgesetzt wird. Sammeln Sie das Schubladen-Markup mit der richtigen Geste und Fokus.

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**Änderungen überprüfen**

Wechseln Sie zwischen zwei Laschen in unterschiedlichen Tiefen des Stapels.

[Referenz zum Beispiel](/de/components/bottom-sheet/)

## Ergebnis prüfen

Öffnen Sie eine Karte zweimal, kehren Sie zuerst zum Entwurf zurück, überprüfen Sie die native Rückseite und verlinken Sie nach einem Kaltstart.

## Was FFCrate unterstützt

Drawer- und native Tabs, interaktive Übergänge und Systemstacks erfordern separate Schnittstellenimplementierungen.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://reactnavigation.org/docs/getting-started/)
