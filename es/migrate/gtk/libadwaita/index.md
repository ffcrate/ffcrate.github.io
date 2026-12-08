# libadwaita → FFCrate

Biblioteca · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | ColorRole, Tema y Modo Anfitrión |

## Porta la función

Transfiere preferencias hileras, estado de navegación dividido y fuera de línea para los controles y la vista adaptativa. Ahorre el cambio de tema habitual y atajos de teclado.

### Grupos y diálogos

Convertir la configuración en secciones y mantener el orden del teclado. Para apilar adaptable, mida el tamaño de la ventana de trabajo.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Verifica los cambios**

Compruebe atrás desde Ajustes y Escape en confirmación.

[Referencia del ejemplo](/es/components/dialog/)

### Temas y preferencias del sistema

Transferencia de fichas y semántica estatal. Preferencia del sistema se aplica a nivel de host, y las variaciones locales se aplican en el árbol.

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

Cambiar el tema durante un diálogo abierto.

[Referencia del ejemplo](/es/libraries/theme/)

## Comprueba el resultado

Revise la ventana estrecha y amplia, regrese de los detalles y las tecnologías de atención focal.

## Qué admite FFCrate

La apariencia GNOME y los widgets libadwaita específicos requieren un diseño propio o la preservación GTK.

[Documentación de FFCrate](/es/libraries/controls/) · [Fuente primaria](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
