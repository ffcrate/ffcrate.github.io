# WinUI / Windows App SDK → FFCrate

Porta una ventana o página de WinUI. Mantén activación y empaquetado de Windows en el entorno.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | Nodo, vista!, función de línea |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | WindowSpec y TitleBar |
| `AutomationPeer, FocusManager` | Nodo y ElementRef semántica |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Elementos, x:Bind y DataTemplate

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Toggle the flag and keep the enclosing row identity unchanged.

### Windows , AppWindow y Title Bar

Mueva la posición, los modos, el cromo y las zonas interactivas de la tapa. Coincide con la disponibilidad de los botones y el área de arrastre y caída.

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

Arrastre la ventana y compruebe maximizar/restore desde el teclado.

[Referencia del ejemplo](/es/libraries/desktop/)

### Funciones, acción y enfoque

Guardar el papel, el nombre, las acciones disponibles y el enfoque del elemento. Para una página incrustada, compruebe por separado la transición entre su árbol y la escena.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Verifica los cambios**

Encuentra el campo a través de la automatización UI y realiza la acción de enfoque.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Ciclo de vida, activación y MSIX

Procesar la activación de instancias abiertas y cerradas. Registrar el protocolo en el método de entrega elegido y comprobar la versión del paquete.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Verifica los cambios**

Abra un enlace para ambos estados del proceso, y luego compruebe la actualización.

8,662 GitHub · estrellas WinUI a partir de 2026-12-04. [Fuente del indicador](https://github.com/microsoft/microsoft-ui-xaml)

## Comparación con FFCrate

### Interface and OS

#### `WinUI / Windows App SDK`

WinUI 3 proporciona controles Windows nativos y la integración Windows App SDK.

[Documentación del proyecto](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate implementa un árbol Rust común para macOS , Windows , iOS , Android y Web. El host Windows conecta la ventana, MSIX, activación y Automatización UI a la escena.

[Documentación de FFCrate](/es/libraries/desktop/)

### Suministro y activación externa

#### `WinUI / Windows App SDK`

La Windows App SDK proporciona mecanismos de activación y los conecta a la identidad del paquete.

[Documentación del proyecto](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

FFCrate permite un modelo para ejecutar comandos de ventana, recibir enlaces profundos y recibir datos de Share Target. Los ajustes del sistema permanecen en el manifiesto Windows.

[Documentación de FFCrate](/es/api/#ffcrate-share)

## Anota el comportamiento original

Encuentra islas XAML, plantillas personalizadas, AppInstance, MSIX activación, WindowId y controles disponibles a través de la UIA.

## Porta la vista

Mueva la ventana y los comandos básicos a Application/Scene. Para superficies nativas existentes, consulte la transmisión Embedded y evento del propietario de HWND.

## Datos y anfitrión

Mantenga la identidad del paquete y el formato de datos. Mover las activaciones y Compartir Meta junto con los roles manifiestos y semánticos del árbol FFCrate.

## Compara las dos versiones

Ejecutar la actualización MSIX, abierta desde la hoja de Compartir, enfocar a Narrator, diferentes DPIs y lanzar una segunda instancia.

[Documentación del proyecto](https://learn.microsoft.com/en-us/windows/apps/winui/)

## Bibliotecas y herramientas

- [SQLite](/es/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/es/migrate/winui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/es/migrate/winui/community-toolkit/index.md)
- [Windows Community Toolkit](/es/migrate/winui/winui-community-toolkit/index.md)
- [Microsoft Edge WebView2](/es/migrate/winui/webview2/index.md)
