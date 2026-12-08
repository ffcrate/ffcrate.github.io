# .NET MAUI → FFCrate

Port a Shell route while keeping its page parameters, commands and platform permissions.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | Services, external store |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## Port the feature

Move one screen to the same input data.

### XAML, bindings and commands

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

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

**Check your changes**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Shell, tabs and URIs

Save history and Shell settings. Tabs are represented by the state of the application and its own navigation area.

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

Open the URI directly and repeat back from the tab.

### DI and reported properties

Set the port type and area of life, reduce ViewModel generic calls to the usual Rust types. Use a stable image to subscribe to ViewModel.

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

**Check your changes**

Replace the service with a test, check the visibility of the binding in the layer.

[Example reference](/libraries/hooks/#api)

### Handlers, permissions and lifecycle

Transfer only the methods used by the application. To refuse and return from the background, make separate observable transitions.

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

**Check your changes**

Check the operation request on two hosts and return from system settings.

23,319 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/dotnet/maui)

## Comparison with FFCrate

### General presentation

#### `.NET MAUI`

.NET MAUI uses common XAML/C# controls and platform handlers.

[Project documentation](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate supports JSX-like Rust markup for Canvas and DOM. Hosts use system APIs, and Cargo packets are selected according to the desired capabilities.

[FFCrate documentation](/libraries/core/)

### Routes and system events

#### `.NET MAUI`

MAUI Shell connects transitions to URIs, stacks, tabs and panels.

[Project documentation](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

NavigationStack FFCrate stores the state of each route record. Deep links pass through a typed route and can wait for the user to enter.

[FFCrate documentation](/libraries/routing/)

## Record the original behavior

Remove XAML layout, handlers, BindableProperty, Shell routes and registered services. Separately list conditional targets.

## Port the view

Transfer XAML to Node and style roles. Commands to Action, bindings to explicit props and snapshots, Shell to stacks. System functions to host interfaces.

## Data and host

Leave backend .NET or implement the same HTTP contract. For Preferences/SecureStorage, share shared keys, database, and secrets by signing the update rules.

## Compare both versions

Check entry with keyboard, task activation, resumed, stack depth on Back and install the app with the previous version.

[Project documentation](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## Libraries and tools

- [SQLite](/migrate/maui/sqlite/index.md)
- [WinUI / Windows App SDK](/migrate/maui/winui/index.md)
- [SkiaSharp](/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/migrate/maui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/migrate/maui/community-toolkit/index.md)
- [.NET MAUI Shell](/migrate/maui/maui-shell/index.md)
