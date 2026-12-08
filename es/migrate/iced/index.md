# hielo → FFCrate

Conserva los mensajes y la lógica de actualización. Sustituye el árbol de widgets y asigna las tareas y suscripciones al entorno.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | Worklet, efecto de limpieza, StoreSignal |
| `Row, Column, Length::Fill, Theme` | Vista, Flex, Basis, Roles de Colores |
| `text_input::Id, scrollable::Id` | ElementRef y comandos de nodo |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Vista/actualización del Elm y Mensaje

Both reducers receive a typed message and modify the supplied counter.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**Verifica los cambios**

Dispatch Add twice and Reset. Both reducers produce 1, 2 and 0.

### Tareas y suscripción

Una tarea de un solo recurso y una suscripción a largo plazo llevan a cabo diferentes contratos. Los eventos vienen al modelo a través de la identificación y pruebas de relevancia.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

Cancelar el cálculo, compare progreso y reiniciar.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Widgets, longitudes y configuración de la vista

Calcular una regla para la asignación del espacio en cada eje, transferir el tema a funciones semánticas y variantes probables.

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

Compare texto corto y largo con el mismo tamaño de la ventana.

[Referencia del ejemplo](/es/libraries/layout/)

### Direcciones de enfoque, desplazamiento y programa

Para el pergamino, mantenga el offset separado del foco y recupere después de la construcción.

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

Compruebe el cambio de enfoque con el botón y vuelva a la posición de la lista.

[Referencia del ejemplo](/es/libraries/hooks/#api)

32,200 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/iced-rs/iced)

## Comparación con FFCrate

### Modelo de acción

#### `iced`

Enlaces reforzados Mensaje, actualización y visualización en un ciclo de aplicación similar a Elm.

[Documentación del proyecto](https://book.iced.rs/)

#### FFCrate

FFCrate también le permite dejar la actualización explícita, y construir una marca independiente de Nodo. El mismo modelo se puede alimentar al navegador SSR sin eventos de sobreescritura.

[Documentación de FFCrate](/es/libraries/core/)

### Suministro y ejemplos

#### `iced`

Iced ejecuta widgets reutilizables en el escritorio y Web con la configuración de host.

[Documentación del proyecto](https://book.iced.rs/)

#### FFCrate

FFCrate suministra un catálogo de historias compartidas para escritorio, hosts móviles y navegadores, así como sus propias herramientas de construcción para Windows y macOS.

[Documentación de FFCrate](/es/libraries/storybook/)

## Anota el comportamiento original

Escribe abajo Mensaje → Actualización, Suscripción y Parejas de tarea. Seleccione una pantalla con Canvas y un resultado asincrónico que tiene consultas competitivas.

## Porta la vista

Mantenga la actualización Rust separado y llámalo desde Scene::update , transfiera el árbol a Nodo. Suscripciones y Tick se conectan a través de eventos de host. Converso ancho/longitud a explícitamente Ver restricciones.

## Datos y anfitrión

Transfer Task al paquete de trabajo, deje la cancelación y la idempotencia con el propietario. Canvas-primitives transfer a las operaciones y verifique la salida del sombreador GPU.

## Compara las dos versiones

Compruebe el rastro del estado, cerrando la ventana con una suscripción activa, el comportamiento del portapapeles del sistema y el orden del teclado.

[Documentación del proyecto](https://book.iced.rs/)

## Bibliotecas y herramientas

- [wgpu](/es/migrate/iced/wgpu/index.md)
- [Druid / Piet](/es/migrate/iced/druid/index.md)
- [Winit](/es/migrate/iced/winit/index.md)
- [iced_aw](/es/migrate/iced/iced-aw/index.md)
- [Ideados lienzos](/es/migrate/iced/iced-canvas/index.md)
