# SolidJS → FFCrate

Traduce las señales y sus valores calculados al estado de la escena. Comprueba qué cambios afectan a cada vista.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | vista!, Rust partido y teclas estables |
| `createEffect, onCleanup, createRoot` | Alcance: : use_effect y limpieza |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Firmas, memorando y seguimiento

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**Verifica los cambios**

Type PA, then clear the field. Check the same matching items in both versions.

### Show, For and JSX

Separar el enlace al registro desde el enlace hasta el índice. Al ordenar, el nodo va después de la grabación, porque la clave se toma del modelo.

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

Echa un vistazo a la clasificación con edición abierta.

### Efectos, Escala de raíz y limpieza

Hacer explícitos las dependencias, registrar el efecto después del compromiso, y vincular la vida útil del recurso a la instancia.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Verifica los cambios**

Al desmontar y reingresar, el recurso se abre exactamente una vez.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Recursos, Suspenso y Errores

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Verifica los cambios**

Compruebe la respuesta de espera, lista y incorrecta en una página.

### Navegación y parámetros

Ahorre cada dirección externa y valores de parálisis de búsqueda. Para el diseño del niño, mantenga el área contextual estable.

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

Haga clic en el enlace, copie la URL y abra una pestaña en blanco.

37,084 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/solidjs/solid)

## Comparación con FFCrate

### Suscripciones y cálculos

#### `SolidJS`

Efectos sólidos para la lectura de las señales mediante actualizaciones de seguimiento finamente arraigadas.

[Documentación del proyecto](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

FFCrate le permite escribir una imagen y suscribirse al estado externo, y mantener los cálculos en memo. El contrato widget sigue siendo el mismo cuando usted se mueve de la DOM al huésped nativo.

[Documentación de FFCrate](/es/libraries/hooks/)

### Contenido dilatado

#### `SolidJS`

Usos sólidos recursos y Suspenso para partes cargadas asincrónicamente del árbol.

[Documentación del proyecto](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

En FFCrate , Suspense acepta el recurso y la suspensión tipod. Puede crear y resolver la espera de la habitual Rust -logic de la escena.

[Documentación de FFCrate](/es/libraries/hooks/)

## Anota el comportamiento original

Efectos separados del navegador y accesos DOM de los datos.

## Porta la vista

Implementar los componentes con vista!. Colocar ComponenteScene límites alrededor de secciones independientes actualizadas y utilizar claves de lista explícitas.

## Datos y anfitrión

Nombra los estados de carga rápida y pasa el símbolo de Suspense tipo.Dive las pistas una medición del número de renders, ya que la estrategia fina es diferente.

## Compara las dos versiones

Reproduce un cambio rápido en el parámetro de recursos, cancelación, retroceso y errores de límites anidados.

[Documentación del proyecto](https://docs.solidjs.com/concepts/intro-to-reactivity)

## Bibliotecas y herramientas

- [Tailwind CSS](/es/migrate/solidjs/tailwind/index.md)
- [Vite](/es/migrate/solidjs/vite/index.md)
- [TanStack Query](/es/migrate/solidjs/tanstack-query/index.md)
- [TanStack Virtual](/es/migrate/solidjs/tanstack-virtual/index.md)
- [Principios sólidos](/es/migrate/solidjs/solid-primitives/index.md)
- [Solid Router](/es/migrate/solidjs/solid-router/index.md)
