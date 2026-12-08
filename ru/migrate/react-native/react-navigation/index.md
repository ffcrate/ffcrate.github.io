# Навигация по FFCrate

Библиотека · Частичное покрытие

24 529 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/react-navigation/react-navigation)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `navigation.push, navigation.goBack` | `NavigationStack::push, NavigationStack::pop` |
| `linking, getStateFromPath, beforeRemove` | DeepLinks, recognize и политика Back |
| `BottomTabs, Drawer, nested navigator` | модель вкладок, слои и стеки |

## Как перенести

Сопоставьте имя экрана и его instance key, параметры, вложенные stack/tab и deep links. Для навигации по стеку сохраните данные каждой записи в NavigationStack.

### Переход к деталям и возврат

В официальном уроке push создаёт ещё одну запись Details, а goBack возвращает на шаг назад. Загрузите именованный `NavigationStack` в текущем окне и отрисуйте активную запись. Шапку, системный Back и переходы задаёт приложение. [React Navigation · Moving between screens](https://reactnavigation.org/docs/navigating/)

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

**Что проверить**

Дважды откройте Details и дважды нажмите «Назад». Первый возврат открывает предыдущую запись Details, второй возвращает на главный экран.

### Linking, guards и Back

Примените одну схему входящих ссылок с проверкой параметров. Уточните политику аппаратного Back при модальном окне и клавиатуре.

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

**Что проверить**

Воспроизведите холодный вход, затем Back с открытой клавиатурой.

### Tabs, Drawer и вложенные стеки

Определите, у кого хранится история вкладки и когда она сбрасывается. Разметку drawer соберите с нужным жестом и фокусом.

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

**Что проверить**

Переключитесь между двумя вкладками на разных глубинах стека.

[Документация к примеру](/ru/components/bottom-sheet/)

## Проверка результата

Откройте одну карточку дважды, вернитесь к черновику первой, проверьте native back и ссылку после холодного старта.

## Что поддерживается в FFCrate

Drawer и native tabs, интерактивные переходы и системные стеки требуют отдельной реализации интерфейса.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://reactnavigation.org/docs/getting-started/)
