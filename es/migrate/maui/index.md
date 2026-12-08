# .NET MAUI → FFCrate

Porta una ruta de Shell y conserva parámetros, comandos y permisos de plataforma.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | Servicios, tienda externa |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### XAML, encuadernaciones y comandos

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

**Verifica los cambios**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Shell, tabs and URIs

Guardar la historia y la configuración de Shell. Las pestañas están representadas por el estado de la aplicación y su propio área de navegación.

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

**Verifica los cambios**

Abra la URI directamente y repita de nuevo de la pestaña.

### DI y propiedades reportadas

Establecer el tipo de puerto y el área de la vida, reducir las llamadas genéricas de ViewModel a los tipos Rust habituales. Utilice una imagen estable para suscribirse a ViewModel.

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

**Verifica los cambios**

Reemplazar el servicio con una prueba, comprobar la visibilidad de la unión en la capa.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Empleadores, permisos y ciclo de vida

Transfiera sólo los métodos utilizados por la aplicación. Para rechazar y regresar del fondo, realizar transiciones observables separadas.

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

**Verifica los cambios**

Compruebe la solicitud de operación en dos anfitriones y volver de la configuración del sistema.

23,319 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/dotnet/maui)

## Comparación con FFCrate

### Presentación general

#### `.NET MAUI`

.NET MAUI utiliza controles XAML/C# comunes y controladores de plataforma.

[Documentación del proyecto](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate admite JSX -como Rust marcado para Canvas y DOM. Los hosts utilizan APIs del sistema, y los paquetes de Cargo se seleccionan de acuerdo con las capacidades deseadas.

[Documentación de FFCrate](/es/libraries/core/)

### Rutas y eventos de sistema

#### `.NET MAUI`

MAUI Shell conecta las transiciones a URIs, pilas, fichas y paneles.

[Documentación del proyecto](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

NavigationStack FFCrate almacena el estado de cada registro de ruta. Los enlaces profundos pasan a través de una ruta de tipo y pueden esperar a que el usuario entre.

[Documentación de FFCrate](/es/libraries/routing/)

## Anota el comportamiento original

Eliminar el diseño de XAML, manejadores, BindableProperty, rutas Shell y servicios registrados. Listar separadamente objetivos condicionales.

## Porta la vista

Transfiera XAML a funciones de Nodo y estilo. Comandos a Acción, acoplamientos a props y instantáneas explícitos, Shell a pilas. Funciones del sistema para albergar interfaces.

## Datos y anfitrión

Leave backend .NET o implementar el mismo contrato HTTP. Para Preferencias/SecureStorage, compartir claves compartidas, base de datos y secretos firmando las reglas de actualización.

## Compara las dos versiones

Comprueba la entrada con teclado, activación de tareas, reanuda, apila la profundidad en Volver e instala la aplicación con la versión anterior.

[Documentación del proyecto](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## Bibliotecas y herramientas

- [SQLite](/es/migrate/maui/sqlite/index.md)
- [WinUI / Windows App SDK](/es/migrate/maui/winui/index.md)
- [SkiaSharp](/es/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/es/migrate/maui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/es/migrate/maui/community-toolkit/index.md)
- [.NET MAUI Shell](/es/migrate/maui/maui-shell/index.md)
