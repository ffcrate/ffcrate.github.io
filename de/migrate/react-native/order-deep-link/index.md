# Open an order from a deep link

Keep the existing order URL, open it in a cold or running app and return to the orders list with Back.

## Reaktionsnavigation {#react-native}

The application already registers the custom scheme on iOS and Android. The navigation container receives the linking configuration below. The order screen in the existing app accepts only positive numeric IDs.

```tsx orderLinking.ts
import type { LinkingOptions } from "@react-navigation/native";

type OrdersRoutes = { Orders: undefined; Order: { id: string } };

export const linking: LinkingOptions<OrdersRoutes> = {
  prefixes: ["local.factory.orders://app"],
  config: {
    initialRouteName: "Orders",
    screens: { Orders: "", Order: "orders/:id" },
  },
};
```

## FFCrate {#ffcrate}

Keep the mobile scheme registration and pass `links()` to the application's `deep_links` configuration. Add the route files relative to the Cargo manifest. In this example `examples/migration_routes/index.rs` exports `PAGE = "orders"` und `examples/migration_routes/orders/[id].rs` exports `PAGE = "order"`.

```rust react_native_link_config.rs
use ffcrate::{DeepLinks, file_routes};

file_routes!("examples/migration_routes", ROUTES, &'static str);
const OPEN_ORDER_LINK: u64 = 70;

fn links() -> DeepLinks {
    DeepLinks::new("local.factory.orders", "app", OPEN_ORDER_LINK).expect("valid scheme")
}
```

## Deliver link events {#events}

Call the handler from `Scene::update`. The app uses the same navigation stack for taps and links. Render its active entry with `NavigationStack::render` and keep the existing access check before showing the order.

```rust react_native_order_links.rs
use ffcrate::{Action, ActionKind, Model, NavigationStack, routing};

fn order_id(url: &str) -> Option<u64> {
    let link = links().parse(url)?;
    routing::recognize(ROUTES, link.path())?
        .param("id")?
        .parse()
        .ok()
        .filter(|id| *id > 0)
}

fn handle_open_order(model: &mut Model, action: &Action) {
    if action.kind != ActionKind::DeepLink || action.id != OPEN_ORDER_LINK {
        return;
    }
    let Some(id) = order_id(&action.value) else {
        return;
    };
    let route = format!("/orders/{id}/");
    let mut stack = NavigationStack::load(model, action.window, "orders", "/");
    if stack.current().route() != route {
        stack.push(model, route);
    }
}
```

## Verify links and Back {#verify}

- Offen `local.factory.orders://app/orders/42` when the app is closed, then again with Order 42 open. The second delivery leaves one visit for that order.
- Press Back from the cold-start case. The orders list is the previous entry.
- Try a different authority and a non-numeric or zero ID. The current screen stays open. Check the existing unauthorized-order path separately.

[React Navigation deep linking](https://reactnavigation.org/docs/deep-linking/) · [FFCrate routing](/de/libraries/routing/)
