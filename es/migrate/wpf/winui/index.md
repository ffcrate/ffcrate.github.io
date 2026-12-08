# WinUI / Windows App SDK → FFCrate

SDK · Necesita un adaptador

8,662 GitHub · estrellas WinUI a partir de 2026-12-04. [Fuente del indicador](https://github.com/microsoft/microsoft-ui-xaml)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | WindowSpec y TitleBar |
| `DependencyProperty, AutomationPeer` | Nodo, Propiedades y Acciones Semánticas |

## Porta la función

Mover los controles y manipuladores XAML necesarios a Escena. Guardar AppInstance, MSIX, notificaciones y plataforma HWND integraciones en unión común.

### Ventana y cromo

Transfiera la región de arrastre y los comandos de ventana. Islas XAML con su propia entrada ahorre una superficie nativa separada.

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

Verifique arrastrar y soltar y acercar entre pantallas.

[Referencia del ejemplo](/es/libraries/desktop/)

### Control y AutomatizaciónPeer

Especifique el nombre, el papel y el comando apropiado de la FFCrate . Las operaciones de área de enfoque obligatorio se realizan a través de ElementRef.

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

Comprueba el Narrator y concéntrate después de eliminar el elemento.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Comprueba el objetivo y el enlace profundo en Cold Start, Narrator, DPI, Full Screen Mode.

## Qué admite FFCrate

Las APIs del sistema Windows usan vendajes de host. Los controles WinUI y las islas XAML no se importan.

[Documentación de FFCrate](/es/libraries/desktop/) · [Fuente primaria](https://learn.microsoft.com/en-us/windows/apps/winui/)
