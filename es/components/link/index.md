# Link

Abre una página o recurso con la semántica de un enlace HTML.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/link/) · [Ejemplo incorporado](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## Ejemplo

```rust
use ffcrate::{Align, BuiltinIcon, ColorRole, IconSize, Node, WindowCommand, component, hooks::Scope, view};

#[component]
fn link(cx: &mut Scope<'_>) -> Node {
    let open = on_press(|e| {
        e.commands
            .push(WindowCommand::OpenBrowser("/guides/start/".into()))
    });
    view! {
        <Column align={Align::Center}>
            <Link key={open} action={open} href="/guides/start/">
                <Row align={Align::Center} gap={4.0}>
                    <Text text="The launch guide" color_role={ColorRole::Accent}/>
                    {BuiltinIcon::ExternalLink.render(IconSize::Xs).color_role(ColorRole::Accent)}
                </Row>
            </Link>
        </Column>
    }
}
```

## Métodos

- `href` ( `impl Into<String>` ) — ruta relativa o dirección HTTP(S) absoluta.
- `text / accessible_name` ( `impl Into<String>` ) — Asignar una referencia en texto plano o nombre accesible.

### Dirección de nombramiento

Seleccione un enlace para pasar a un documento o página. Utilice el texto de la que se entiende el destinatario de la transición. Para el comando en la pantalla actual, se ajusta Button.

### Rutación

El web-render semántico extrae el enlace de `href`. el host Storybook capta las transiciones habituales a través de sus rutas y los direcciones externos dejan al navegador.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
