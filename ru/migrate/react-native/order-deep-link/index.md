# Открытие заказа по deep link

Сохраните адрес заказа, откройте его из закрытого или запущенного приложения и вернитесь к списку заказов.

## Реакция на навигацию {#react-native}

Приложение уже регистрирует свою схему на iOS и Android. Передайте конфигурацию ниже в контейнер навигации. Экран заказа в исходном приложении принимает положительные числовые ID.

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

Сохраните регистрацию схемы на обеих ОС и передайте `links()` в настройку приложения `deep_links`. Добавьте файлы маршрутов относительно Cargo-манифеста. В примере `examples/migration_routes/index.rs` объявляет `PAGE = "orders"`, а `examples/migration_routes/orders/[id].rs` объявляет `PAGE = "order"`.

```rust react_native_link_config.rs
use ffcrate::{DeepLinks, file_routes};

file_routes!("examples/migration_routes", ROUTES, &'static str);
const OPEN_ORDER_LINK: u64 = 70;

fn links() -> DeepLinks {
    DeepLinks::new("local.factory.orders", "app", OPEN_ORDER_LINK).expect("valid scheme")
}
```

## Доставка событий ссылки {#events}

Вызывайте обработчик из `Scene::update`. Нажатия и ссылки используют один стек навигации. Отрисуйте активную запись через `NavigationStack::render` и сохраните проверку доступа к заказу.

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

## Проверьте ссылки и возврат {#verify}

- Откройте `local.factory.orders://app/orders/42` из закрытого приложения. Откройте ту же ссылку ещё раз, пока заказ 42 на экране. В стеке должна остаться одна запись для заказа.
- После запуска по ссылке нажмите «Назад». Должен открыться список заказов.
- Попробуйте другой хост ссылки, нечисловой и нулевой ID. Текущий экран должен остаться открытым. Отдельно проверьте заказ, к которому у пользователя нет доступа.

[Deep links в React Navigation](https://reactnavigation.org/docs/deep-linking/) · [Маршрутизация FFCrate](/ru/libraries/routing/)
