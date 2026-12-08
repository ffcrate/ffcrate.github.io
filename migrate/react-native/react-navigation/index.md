# React Navigation → FFCrate

Library · Partial coverage

24,529 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/react-navigation/react-navigation)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `navigation.push, navigation.goBack` | `NavigationStack::push, NavigationStack::pop` |
| `linking, getStateFromPath, beforeRemove` | DeepLinks, Recognize and Back Policy |
| `BottomTabs, Drawer, nested navigator` | tab-model |

## Port the feature

Match the screen name and its instance key, settings, nested stack/tab and deep links. To navigate the stack, save the data of each record in NavigationStack.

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

**Check your changes**

Open Details twice and go back twice. Verify that the first Back reveals the previous Details entry and the second returns home.

### Linking, guards and back

Apply a single inbound link scheme to check parameters. Clarify the hardware Back policy for the modal window and keyboard.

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

**Check your changes**

Play the cold input, then Back with the keyboard open.

### Tabs, Drawer and nested stacks

Identify who has the history of the tab and when it is reset. Gather the drawer markup with the right gesture and focus.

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

**Check your changes**

Switch between two tabs at different depths of the stack.

[Example reference](/components/bottom-sheet/)

## Verify the result

Open one card twice, return to the draft first, check the native back and link after a cold start.

## What FFCrate supports

Drawer and native tabs, interactive transitions, and system stacks require separate interface implementations.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://reactnavigation.org/docs/getting-started/)
