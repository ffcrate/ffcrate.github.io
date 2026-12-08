# MahApps.Metro → FFCrate

Biblioteca · Cobertura parcial

9,841 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/MahApps/MahApps.Metro)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | Tema, ColorRole, clases |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## Porta la función

Transfiere el diccionario de recursos a la paleta y los roles. Anota MetroWindow, Flyouts y opciones de diálogo personalizadas, transfierelos a WindowSpec y capas.

### Temas, acentos y recursos

Mover acentos y roles, comprobar el brillo y el contraste independientemente del tema del sistema.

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

Abra el mismo panel en temas ligeros y oscuros.

[Referencia del ejemplo](/es/libraries/theme/)

### MetroWindow, Flyouts and Dialogs

Coincide con las ventanas de cromo y el orden de las capas, incluyendo el teclado y el cierre.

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

Echa un vistazo al movimiento, maximizar y volver el foco de Dialog.

[Referencia del ejemplo](/es/components/dialog/)

## Comprueba el resultado

Revise el contraste del tema activo, la ventana con otro DPI y la transición de enfoque a Flyout.

## Qué admite FFCrate

Las visuales basadas en la plataforma y la forma exacta de controles requerirán personalización.

[Documentación de FFCrate](/es/libraries/theme/) · [Fuente primaria](https://github.com/MahApps/MahApps.Metro)
