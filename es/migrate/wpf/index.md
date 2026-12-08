# WPF → FFCrate

Porta una vista XAML y compara enlaces, comandos y validación.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | Nodo, vista!, función de línea |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | Ventanas, Eventos y Nodo Semántica |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### XAML y Datatemplate

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Verifica los cambios**

Reorder two records with the same title and check that their identities stay distinct.

### Binding, ICommand y ViewModel

Seleccione los valores de ViewModel en el modelo, CanExecute en el cálculo de disponibilidad, y PropertyChanged en la suscripción.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Verifica los cambios**

Para el mismo modelo, compruebe el habilitado visual y la acción con la misma regla.

### Recursos, Grid y Adorners

Mueva los recursos en fichas y reglas de diseño. Adorner, que se mide en relación con el artículo, expresa la capa posicionada.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compruebe los dos temas, el DPI y la visibilidad de la capa por encima del marco.

[Referencia del ejemplo](/es/libraries/layout/)

### Windows , Dispatcher y Automatización UI

Envíe ventanas y comandos a través del host proporcionado. Compruebe los roles y el enfoque separadamente con Windows UI Automation.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Verifica los cambios**

Test Cold Start, Propietario Modal, Lectura de Tab y Firma.

[Referencia del ejemplo](/es/libraries/desktop/)

7,773 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/dotnet/wpf)

## Comparación con FFCrate

### Modelo e interfaz

#### `WPF`

WPF vincula plantillas XAML a comandos y encuadernación en Windows.

[Documentación del proyecto](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate describe el estado y las acciones en Rust, luego utiliza un árbol común para Windows y otros anfitriones. En la escena, puede comprobar la respuesta a los comandos en Testkit.

[Documentación de FFCrate](/es/libraries/core/)

### Windows y documentos

#### `WPF`

WPF integra la ventana nativa, la impresión y las interacciones de escritorio Windows.

[Documentación del proyecto](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

FFCrate añade sus propios comandos de ventana, barra de títulos y control de eventos.La pantalla compartida puede utilizar documentos del sistema, imprimir e ingresar Meta de Compartir a través de paquetes FFCrate.

[Documentación de FFCrate](/es/libraries/desktop/)

## Anota el comportamiento original

Remove IDataErrorInfo, ICommand, ObservableCollection, virtualizing panels, Dispatcher and custom UI Automation provider.

## Porta la vista

Traducir ControlTemplate a funciones Node, tabla a ffcrate-table con ID estable, comandos a Acción. Deja la ventana con HWND al antiguo host hasta que marque el puerto.

## Datos y anfitrión

Reutiliza el contrato de dominio HTTP/IPC. Conclusión de Match ViewModel al modelo de escena. Las bibliotecas interprocesas se conectan en el lado de la aplicación.

## Compara las dos versiones

Compruebe la interfaz de usuario de automatización, el DPI de pantalla múltiple, el orden de pestañas, la entrada de número localizado y la clasificación de mesa grande.

[Documentación del proyecto](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## Bibliotecas y herramientas

- [SQLite](/es/migrate/wpf/sqlite/index.md)
- [MahApps.Metro](/es/migrate/wpf/mahapps/index.md)
- [WinUI / Windows App SDK](/es/migrate/wpf/winui/index.md)
- [SkiaSharp](/es/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/es/migrate/wpf/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/es/migrate/wpf/community-toolkit/index.md)
- [Microsoft Edge WebView2](/es/migrate/wpf/webview2/index.md)
