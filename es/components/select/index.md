# Select

Busca en grupos de opciones y elige una o varias con un botón de apertura personalizable.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/select/) · [Ejemplo incorporado](/playground/embed/components/select/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, options: &[SelectOption]) -> Node {
    let key = cx.action("projects");
    let picker = Select::new(key, cx.action("choose"), "The car", options).multiple(true);
    // All event kinds use the picker's action ID.
    for kind in [ActionKind::Press, ActionKind::Change, ActionKind::ItemPress, ActionKind::Key] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## Métodos

- `new` ( `(key, action, label, &[SelectOption])` ) — Clave, acción, firma y opciones disponibles.
- `multiple / searchable` ( `bool` ) — Modo de selección de múltiples entradas y campo de filtro.
- `clearable / counter` ( `bool` ) — Purificación de valores seleccionados y contador.
- `popup_width / max_list_height` ( `f32` ) — La anchura del panel y la altura de la lista dentro de él.
- `trigger / search_field / selected_content` ( `impl Into<Node>` ) — El contenido de las ranuras individuales y la sustitución de un botón.
- `render / update` ( `SelectState / Action and window commands` ) — Proyección de estado y procesamiento de eventos del selector.

### Una o varias opciones

Dale a cada uno `SelectOption` un ID de número constante. agrupar las opciones vecinas a través de `group`, agregar sinónimos a `keywords` y activar el contador si es importante que el usuario ve el número de registros seleccionados.

### El estado y los acontecimientos

Carga `SelectState` con las claves de la ventana y Select. En `Scene::update`, envía el evento y la cola de comandos a `Select::update` y guarda el estado nuevo. Consulta `selected()` para filtrar la lista o guardar el formulario.

### Su botón, búsqueda y líneas

`trigger` proporciona un Pressable personalizado, `search_field` configura el campo de una línea y `selected_content` sustituye el contenido predeterminado del botón. `SelectOption::content` y `height` pueden mostrar un icono, una etiqueta y una segunda línea.

### El teclado y el resultado vacío

Moviendo las arcas, seleccione Enter y cierre Escape. Los puntos desactivados se mueven. Para una búsqueda vacía, puede transmitir una marca separada a través de `empty_content`.

[Rust API](/api/rust/ffcrate/struct.Select.html)
