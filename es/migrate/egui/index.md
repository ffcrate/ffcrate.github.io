# egui → FFCrate

Pasa un panel de modo inmediato a una escena con acciones explícitas y claves estables.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | Nodo, Scene::view y Escena:: |
| `Id, Memory, persistent state` | Scope::use_state y llaves estables |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | escritorio: Aplicación y ventana |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Construcción de personal y nodos explícitos

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**Verifica los cambios**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Estado e identificadores

Seleccione el estado de la herramienta y los parámetros constantes. Almacene el valor de tiempo en Scope. Guarde las imágenes para la recuperación en su propio formato.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Verifica los cambios**

Duplicar el panel y comprobar el estado independiente de las instancias.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Panel, ScrollArea y tabla

Mueva los límites de los paneles, la altura de la fila, y el estado de clasificación. Grandes tablas son juzgadas por las filas visibles y el pergamino.

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**Verifica los cambios**

Cambiar el ancho de la ventana y ordenar la tabla con un filtro activo.

[Referencia del ejemplo](/es/libraries/table/)

### Zona de dibujo y de propiedad

Traducir el icono y la geometría estática separadamente del pasaje GPU. Si el callback dibuja texturas wgpu, diseñe una superficie host con un ciclo de vida claro.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Verifica los cambios**

Compare la escala del DPI y separe el costo del sorteo del cálculo de datos.

[Referencia del ejemplo](/es/components/icon/)

### Embedding, ventanas y eventos

Establecer el propietario del bucle de evento, fuente DPI y estado de ventana. En otro host de ventana, comprobar el soporte de la plataforma antes de reemplazar.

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

Roll, restaurar y abrir una segunda ventana con el nombre y enfoque correctos.

[Referencia del ejemplo](/es/libraries/desktop/)

32,637 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/emilk/egui)

## Comparación con FFCrate

### Ciclo de Vida Interfaz

#### `egui`

egui construye la UI en modo inmediato y vincula la memoria interna del widget a su Id.

[Documentación del proyecto](https://github.com/emilk/egui)

#### FFCrate

FFCrate organiza llaves, estado editable y ciclo de vida en un árbol sostenido, por ejemplo, el editor conserva estado y enfoque cuando se transfiere a través de Portal.

[Documentación de FFCrate](/es/components/portal/)

### Interfaz de navegador

#### `egui`

egui utiliza eframe para ejecutar una aplicación en un entorno nativo o web.

[Documentación del proyecto](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate puede producir HTML semántico, hidratar DOM y utilizar formularios del navegador. Un directorio de historia vincula escenas específicas a un anfitrión nativo.

[Documentación de FFCrate](/es/libraries/web/)

## Anota el comportamiento original

Encuentra todas las fuentes de Id, dependencia de entrada de marco, llamadas de pintura manual, egui::Memory, y Ctrl/Command listen.

## Porta la vista

Reescribir CentralPanel y SidePanel como estable View/CollapsibleSidebar, galerías como FlashList. Para dibujar, desmontar la forma, cosecha, coordenadas y golpe de prueba por capas Canvas.

## Datos y anfitrión

Guarde los datos serializados y ponga la carga de redibuja en un fregadero independiente de eventos. No almacene el modelo de dominio dentro de la respuesta temporal o el índice de cadena actual.

## Compara las dos versiones

Compare el teclado, el DPI y la ventana al retransmitir, revolviendo un gran gráfico y recuperando datos guardados después de actualizar.

[Documentación del proyecto](https://github.com/emilk/egui)

## Bibliotecas y herramientas

- [wgpu](/es/migrate/egui/wgpu/index.md)
- [Winit](/es/migrate/egui/winit/index.md)
- [embedded-graphics](/es/migrate/egui/embedded-graphics/index.md)
- [Rive](/es/migrate/egui/rive/index.md)
- [egui_plot](/es/migrate/egui/egui-plot/index.md)
- [eframe](/es/migrate/egui/eframe/index.md)
- [egui_extras](/es/migrate/egui/egui-extras/index.md)
- [Slint/imágenes incrustadas](/es/migrate/egui/embedded/index.md)
