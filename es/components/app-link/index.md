# AppLink

Valida un URI y pásalo a la aplicación registrada para abrirlo.

Plataformas: Un enlace web y un manipulador macOS o Windows.

[Controles Storybook](/playground/components/app-link/) · [Ejemplo incorporado](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, BuiltinIcon, DeepLinks, GlobalId, IconSize, Node, component, hooks::Scope, view};

#[component]
fn app_link(cx: &mut Scope<'_>) -> Node {
    let stage = use_state(|| 0_u8);
    let open = on_press(|e| stage.set(e, 1));
    let confirm = on_press(|e| stage.set(e, 2));
    let cancel = on_press(|e| stage.set(e, 0));
    let links = DeepLinks::new("ffcrate-preview", "app", open).unwrap();
    let link = links.url("/session?state=verified").unwrap();
    let trigger = view! {
        <AppLink link={&link} key={open} action={open}>
            <Row align={Align::Center} gap={4.0}>
                <Text text="Open app"/>
                {BuiltinIcon::ExternalLink.render(IconSize::Xs)}
            </Row>
        </AppLink>
    };
    let content = match *stage.get() {
        1 => Some(view! {
            <Dialog id={GlobalId::new(36)} title="Open the application?" on_dismiss={cancel}>
                <Button key={confirm} action={confirm} label="Continued"/>
            </Dialog>
        }),
        2 => Some(view! { <Text text={format!("Received link {}", link.path())}/> }),
        _ => None,
    };
    view! {
        <View class="items-center gap-2">{trigger}{content}</View>
    }
}
```

## Métodos

- `DeepLinks::new` ( `(scheme, authority, action)` ) — Crea la configuración del controlador URI.
- `DeepLinks::url` ( `&str → Option<DeepLink>` ) — Forma una dirección desde caminos y parámetros.
- `Node::app_link` ( `&DeepLink → Node` ) — Ejecuta un enlace al esquema registrado en el navegador.

### Regreso del navegador

Configure el mismo esquema de URI en la aplicación y el paquete de sistema. La página de entrada completa puede extraer un enlace de retorno. El navegador y el sistema operativo procesan la apertura del procesador registrado.

### Obtener parámetros

`DeepLinks` verifica el esquema, el destinatario y la sintaxis de los direcciones. Después de recibir un llamamiento, verifique separadamente la designación de la ruta y los parámetros de la sesión. Para entrar, comparar `state` con el valor que la aplicación ha guardado al iniciar.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
