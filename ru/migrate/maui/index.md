# .NET MAUI - FFCrate

Перенесите маршрут Shell, сохранив параметры страницы, команды и разрешения.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | Services, внешний store |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## Как перенести

Перенесите один экран на тех же входных данных.

### XAML, bindings и команды

Покажите текущее число. Add увеличивает его, Reset возвращает к нулю. Значение хранит сам экран.

```xaml
<VerticalStackLayout xmlns="http://schemas.microsoft.com/dotnet/2021/maui">
  <Label Text="{Binding Count, StringFormat='Count {0}'}" />
  <Button Text="Add" Command="{Binding AddCommand}" />
  <Button Text="Reset" Command="{Binding ResetCommand}" />
</VerticalStackLayout>
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**Что проверить**

Нажмите Add дважды, затем Reset. Счётчик покажет 2, а затем 0.

### Shell, tabs и URI

Сохраните ведение истории и параметры Shell. Вкладки представлены состоянием приложения и собственной областью навигации.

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

Откройте URI напрямую и повторите Back из вложенной вкладки.

### DI и сообщаемые свойства

Задайте тип порта и область жизни, generic-вызовы ViewModel сведите к обычным Rust-типам. Для подписки на ViewModel используйте стабильный снимок.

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

**Что проверить**

Подмените сервис на тестовый, проверьте видимость привязки в слое.

[Документация к примеру](/ru/libraries/hooks/#api)

### Handlers, permissions и lifecycle

Перенесите только методы, которыми пользуется приложение. Для отказа и возвращения из фона заведите отдельные наблюдаемые переходы.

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

**Что проверить**

Проверьте запрос операции на двух хостах и возврат из системных настроек.

23 319 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/dotnet/maui)

## Сравнение с FFCrate

### Общее представление

#### `.NET MAUI`

.NET MAUI применяет общие XAML/С#-контролы и платформенные handlers.

[Документация](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate поддерживает JSX-подобную Rust-разметку для Canvas и DOM. Хосты используют системные API, а Cargo-пакеты выбираются по нужным возможностям.

[Документация FFCrate](/ru/libraries/core/)

### Маршруты и системные события

#### `.NET MAUI`

MAUI Shell связывает переходы с URI, стеками, вкладками и панелями.

[Документация](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

NavigationStack FFCrate сохраняет состояние каждой записи маршрута. Deep links проходят через типизированный маршрут и могут дождаться входа пользователя.

[Документация FFCrate](/ru/libraries/routing/)

## Исходное поведение

Снимите XAML layout, handlers, BindableProperty, Shell маршруты и зарегистрированные сервисы. Отдельно перечислите conditional targets.

## Перенос представления

Перенесите XAML в Node и стилевые роли. Команды — в Action, bindings — в явные props и снимки, Shell — в стеки. Системные функции разнесите по интерфейсам хоста.

## Данные и хост

Оставьте backend .NET или реализуйте тот же HTTP-контракт. Для Preferences/SecureStorage разделите общие ключи, базу и секреты, подписав правила обновления.

## Сравнение двух версий

Проверьте entry с клавиатурой, task activation, resumed, глубину стека на Back и установку приложения с прежней версией.

[Документация](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## Библиотеки и инструменты

- [SQLite](/ru/migrate/maui/sqlite/index.md)
- [WinUI / Windows App SDK](/ru/migrate/maui/winui/index.md)
- [SkiaSharp](/ru/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/ru/migrate/maui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Мауи](/ru/migrate/maui/community-toolkit/index.md)
- [.NET MAUI Shell](/ru/migrate/maui/maui-shell/index.md)
