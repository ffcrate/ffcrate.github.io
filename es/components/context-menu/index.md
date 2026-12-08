# ContextMenu

Abre un menú junto al puntero. Mantén abierto el submenú mientras el puntero se acerca a él.

Las plataformas son macOS, Windows y Canvas/ Wasm.

[Controles Storybook](/playground/components/context-menu/) · [Ejemplo incorporado](/playground/embed/components/context-menu/)

## JSX

```rust
use ffcrate::{ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    let export = on_press(|e| e.model.set("export", "csv"));
    let actions = ContextMenu::new([MenuItem::action("Download the CSV", export)]);
    view! { <Column context_menu={actions} class="p-4"><Text text="Report"/></Column> }
}
```

## Ejemplo

```rust
use ffcrate::{ColorRole, ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn context_menu(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| String::from("Select the format of download"));
    let csv = on_press(|e| {
        status.set(e, String::from("CSV format selected"))
    });
    let menu = ContextMenu::new([MenuItem::submenu("Export", [MenuItem::action("CSV", csv)])]);
    view! {
        <Column height={96.0} padding={13.0} gap={6.0} radius={8.0}
                background_role={ColorRole::AccentSoft} context_menu={menu}>
            <Text text="Right click on the report"/>
            <Text text={status.get().as_str()}/>
        </Column>
    }
}
```

## Métodos

- `ContextMenu::new` ( `Iterable<MenuItem>` ) — Temas de alto nivel.
- `MenuItem::action / submenu` ( `(Text, u64) / (Text, points)` ) — Acción de una escena o grupo anidado.
- `style` ( `MenuStyle` ) — Colores y geometría del menú nativo.

### Grupos y acciones invertidas

Añadir el menú a la zona o registro. Utilice `MenuItem::submenu` para un grupo de comandos y `separator` para dividir visualmente. En el ejemplo del menú se abre con el botón derecho del ratón.

### Instrucciones y teclado

El menú mantiene la subversión abierta mientras el indicador se mueve hacia los puntos insertados por diagonal. Los disparos moverán el foco, Enter realiza la acción, Escape cierra el menú.

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
