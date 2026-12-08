# Avalonia → FFCrate

Traduce los enlaces XAML y los estilos de recursos de una pantalla y compruébala en cada sistema de escritorio.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | Nodo, vista!, función de montaje |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | Ver, clases, roles de color |
| `ApplicationLifetime, TopLevel` | WindowSpec, adaptadores de plataforma |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### AXAML, Plantillas y Controles

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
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

### ReactiveUI y equipos

Determina la imagen que estás viendo, la elegibilidad del comando, y el tiempo de limpieza. Empuja la actualización sólo después de cambiar la fuente.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Verifica los cambios**

Compruebe dos suscripciones y suelte uno al salir.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Estilos, pseudoclases e indentaciones

Reemplazar selectores con opciones y clases explícitas. Para colores, utilice roles semánticos para preservar temas.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Verifica los cambios**

Comprobar el aparador, el enfoque y el sistema cambiar el tema de la luz.

[Referencia del ejemplo](/es/libraries/theme/)

### Ventanas anfitriones y matriz de plataforma

Deplorar el lanzamiento a los hosts FFCrate válidos. Antes de cambiar, comprobar las características del sistema, DPI y el soporte de accesibilidad en el sistema operativo objetivo.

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

Compruebe el cierre de la ventana del niño y la instancia principal activa restante.

[Referencia del ejemplo](/es/libraries/desktop/)

31,912 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/AvaloniaUI/Avalonia)

## Comparación con FFCrate

### Marcar en diferentes hosts

#### `Avalonia`

Avalonia utiliza XAML, anclas y plantillas para UI multiplataforma.

[Documentación del proyecto](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate describe la presentación de funciones Rust y macros vista!, separando el modelo y el host. El host Web produce elementos DOM semánticos para el mismo Nodo.

[Documentación de FFCrate](/es/libraries/core/)

### Estado de apertura y reubicación

#### `Avalonia`

Avalonia vincula el estado de la pantalla y las vistas de los niños a través de plantillas y propiedades.

[Documentación del proyecto](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

En FFCrate , puede almacenar el estado por ejemplo de ruta, y un editor separado con GlobalId se puede mover entre la capa y el marcado en línea.

[Documentación de FFCrate](/es/components/portal/)

## Anota el comportamiento original

Mark Styles/TemplatedControl, IDataTemplate, Dispatcher y Linux, macOS , Windows , iOS , Android , plataformas web.

## Porta la vista

Convierta ViewModel en instantáneas y acciones, diccionarios de recursos en fichas. Traducir listas/menu en Nodo. Seleccione un host piloto para las plataformas de proyecto reales.

## Datos y anfitrión

Deje los límites de los servicios de ReactiveUI y el sistema claros, deje el código C# detrás del protocolo si es necesario, y convenga en extensiones de Skia y sus estándares de prueba.

## Compara las dos versiones

Compare traversal focal y portapapeles, entrada de texto y UI disparan por separado en anfitriones nativos y web.

[Documentación del proyecto](https://docs.avaloniaui.net/)

## Bibliotecas y herramientas

- [ReactiveUI](/es/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/es/migrate/avalonia/skia-sharp/index.md)
- [CommunityToolkit.Mvvm / Maui](/es/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/es/migrate/avalonia/fluentavalonia/index.md)
- [Microsoft Edge WebView2](/es/migrate/avalonia/webview2/index.md)
- [Wayland / Linux](/es/migrate/avalonia/wayland/index.md)
