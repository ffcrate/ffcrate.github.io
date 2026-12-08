# Angular → FFCrate

Porta una ruta con sus formularios y conserva la duración de los servicios del inyector.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Component, @if, @for, ng-content` | vista!, Rust -tipos, niños Nodos |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | puerto HTTP, solicitud de identificación, imágenes externas |
| `FormControl, FormGroup, ControlValueAccessor` | Campo, Modelo de formulario Rust, ActionKind:: |
| `RouterOutlet, CanActivate, Resolve` | file_routes!, LayoutMatch, mira en la frontera |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Componentes, plantilla y contenido proyectado

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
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

### Firmas y computación

Para el caché FFCrate, seleccione las dependencias explícitamente; sincronizar con el recurso en el efecto después de la confirmación.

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

Reemplazar una entrada y comprobar sólo el conteo que necesita.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Servicios, Inyección y Áreas

Coincide con el token de inyección a un tipo Rust o un treit. Haga las dependencias de la aplicación una vez, redefine las pruebas en el área de escena.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Verifica los cambios**

Abrir dos áreas con diferentes fuentes de pedidos y comparar los resultados.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Observable, HTTP y Respuestas

Transfiera la dependencia de la última solicitud por separado de la cancelación del transporte. Modelo acepta sólo el ID de coincidencia. Suscripciones y disposo siguen siendo la responsabilidad del adaptador.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Verifica los cambios**

La respuesta a la antigua consulta debe venir último y dejar un nuevo resultado.

### Formas reactivas y validadores

Mantén los errores sucios, tocados y servidores en el modelo si cambian el comportamiento de la forma. Desmonta el valor numérico al revisar, guardando el texto escrito.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Verifica los cambios**

La entrada de error no debe enviarse, restablecer restablecimiento de borradores y errores.

### Outlet, guardias, resuelven

Vincular el diseño general a la rama de la ruta del archivo, guardar la protección de datos en el servidor y configurar por separado la pantalla de las páginas públicas y privadas.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Verifica los cambios**

Compare solicitud directa sin sesión, vuelva después de la sesión y 404.

### CDK Overlay and Focus

Sustitúyase la configuración de la capa con los datos y el enfoque de la escena. Transmita las dependencias de un diálogo en particular a través de props o contexto.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Verifica los cambios**

Cerrar Escapar y volver a enfocar el botón de apertura.

[Referencia del ejemplo](/es/libraries/layers/)

101,717 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/angular/angular)

## Comparación con FFCrate

### Gestión de la dependencia

#### `Angular`

Angular utiliza inyectores jerárquicos y proveedores para dependencias de aplicaciones y árboles componentes.

[Documentación del proyecto](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

Los servicios crean áreas tipodas con override. Una interfaz de repositorio puede ser reemplazada con una aplicación de prueba y utilizada en diferentes hosts.

[Documentación de FFCrate](/es/guides/architecture/)

### Marcas y acontecimientos

#### `Angular`

Las plantillas angulares vinculan entradas, salidas y señales al DOM.

[Documentación del proyecto](https://angular.dev/guide/templates)

#### FFCrate

La vista! construye Nodo de las propiedades compiladores-testables. Los eventos pasan por un único contrato de Escena que se puede ejecutar en Testkit.

[Documentación de FFCrate](/es/libraries/macros/)

## Anota el comportamiento original

Inventario de componentes independientes, dependencias en Inyector, guarda rutas, validadores y operadores de RxJS para una sola ruta.

## Porta la vista

Transfiera la plantilla y los oyentes anfitriones para ver!, escriba los formularios y widgets generales o funciones a las directivas. Use Escena o ComponenteEscena para su ciclo de vida.

## Datos y anfitrión

Conecte sus servicios Rust a través de Services::scope o argumentos. Describa la semántica de cancelación / fusión para secuencias y alimenta las imágenes en la escena. Tome las inyecciones SSR del servidor fuera de la madera.

## Compara las dos versiones

Revise los dos alcances anidados, destrucción de suscripciones, validación asinc, seguridad de la ruta y orden semántico del teclado.

[Documentación del proyecto](https://angular.dev/guide/di)

## Bibliotecas y herramientas

- [Playwright](/es/migrate/angular/playwright/index.md)
- [Tailwind CSS](/es/migrate/angular/tailwind/index.md)
- [Zod](/es/migrate/angular/zod/index.md)
- [RxJS](/es/migrate/angular/rxjs/index.md)
- [Material angular / CDK](/es/migrate/angular/angular-material/index.md)
- [NgRx](/es/migrate/angular/ngrx/index.md)
- [ngx-translate](/es/migrate/angular/ngx-translate/index.md)
- [Router angular](/es/migrate/angular/angular-router/index.md)
