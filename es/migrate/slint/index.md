# Slint → FFCrate

Pasa las propiedades, los callbacks y el modelo de lista de un componente Slint a la escena Rust.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `export component, in property, callback` | Rust -Argumentos, Acción |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | Anfitrión de tubos, adaptador de hardware |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Componentes, propiedades y contratiempos

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
}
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

### contenedores verticales y horizontales

Mueva el espaciamiento, el relleno, el tamaño mínimo y el estiramiento, y luego mida la cuadrícula en las resoluciones originales.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compruebe la anchura de las celdas a un ancho pequeño y aumentar el tamaño de la fuente.

[Referencia del ejemplo](/es/libraries/layout/)

### Acoplamientos, modelos y repetidores

Eliminar las computaciones ocultas de la unión de propiedades, calcular de las entradas explícitas. Para un array, tomar una clave estable del valor.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Verifica los cambios**

Modificar un elemento del modelo existente, comprobar el filtro y la posición.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Ventana y entrega de eventos

Asignar eventos a una ventana específica y mantener el orden de actualizaciones. Cuando se incrusta en un ciclo existente, identifique al propietario de los comandos.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Verifica los cambios**

Presione el botón desde dos ventanas y compruebe dónde cambia el estado.

### Hosting incorporado y prototipado

En primer lugar, confirme el host disponible, la entrada y la pantalla. Para un controlador no estándar, cierre el protocolo y deje el renderizado de hardware en el lado antiguo hasta que el adaptador se comprueba.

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

Medir la velocidad de memoria y marco en el tablero y comprobar la pérdida de un toque.

24,812 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/slint-ui/slint)

## Comparación con FFCrate

### Descripción de la pantalla

#### `Slint`

Slint describe propiedades, callbacks, y un árbol visual en .slint, emparejando con Rust o C+.

[Documentación del proyecto](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

FFCrate describe el árbol a través de Rust y la vista! con la verificación Rust tipo. El widget de usuario se puede escribir en el mismo archivo que el manejador de su estado.

[Documentación de FFCrate](/es/libraries/macros/)

### Producción nativa y basada en el navegador

#### `Slint`

Slint le permite seleccionar varias interfaces de salida, incluyendo las que están incrustadas.

[Documentación del proyecto](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

Native FFCrate hosts leen un árbol común de Canvas, y el host web proyecta semántica en el DOM y exporta páginas del mismo código.

[Documentación de FFCrate](/es/libraries/web/)

## Anota el comportamiento original

Desmontar el componente de propiedades públicas, callbacks, StandardListView y estado/transición. Eliminar el tamaño mínimo de la ventana y la plataforma construye.

## Porta la vista

Recoger View/Node y widgets, transferir propiedad vinculante a un valor computable, callback a Acción. Declarar la transición o Moción por separado y guardar las claves a listas dinámicas.

## Datos y anfitrión

Conecte el dominio Rust compartido directamente, reemplace la ventana y el bucle del evento. Para el microcontrolador, prepare el adaptador de Canvas y entrada para una tabla específica.

## Compara las dos versiones

Compare 1×/2× escala, el orden de enfoque y el contador de fase de diseño. Para MCUs, requieren medición de RAM, tamaño binario y ciclo de actualización en el tablero.

[Documentación del proyecto](https://docs.slint.dev/latest/docs/slint/)

## Bibliotecas y herramientas

- [embedded-graphics](/es/migrate/slint/embedded-graphics/index.md)
- [Slint/imágenes incrustadas](/es/migrate/slint/embedded/index.md)
- [Slint Interpreter](/es/migrate/slint/slint-interpreter/index.md)
- [Modelo Slint / ModeloRc](/es/migrate/slint/slint-model/index.md)
- [Wayland / Linux](/es/migrate/slint/wayland/index.md)
