# FluentAvalonia → FFCrate

Biblioteca · Cobertura parcial

1,630 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/amwx/FluentAvalonia)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | ColorRole e Icono Tipod |

## Porta la función

Match NavigationView, título, InfoBar y temas fluidos con vista, navegaciónStack, Toast y sombrero personalizado. Guardar roles de estado y equipo.

### NavegaciónView, ContenidoDiálogo y Ajustes

Mueva el encabezado, el contenido que usted revela, y su estado, y almacene la navegación y capa modal independientemente.

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**Verifica los cambios**

Abre la configuración, cambia la pestaña y vuelve.

[Referencia del ejemplo](/es/components/disclosure/)

### Tema e iconos

Coincide con los modos de tema y las variantes de iconos. Compruebe el contraste general y los nombres de las transacciones semánticas.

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

Compruebe el tema con un menú de contexto activo.

[Referencia del ejemplo](/es/libraries/theme/)

## Comprueba el resultado

Compruebe la divulgación de la navegación y el escalado del sistema, el enfoque de retorno y el tema en dos anfitriones.

## Qué admite FFCrate

Utilice el tema FFCrate para una interfaz común y personalizar sus propios ajustes visuales para la plataforma correcta.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://github.com/amwx/FluentAvalonia)
