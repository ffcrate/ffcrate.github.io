# Migrar de React

Porta una lista con búsqueda desde React y compara las dos pantallas con los mismos registros y acciones.

## Anota qué debe hacer la ruta {#start-with-the-route-behavior}

Ejecuta `ffcrate-agent migrate` para listar las dependencias de origen y generar un prototipo aparte con el JSX compatible. Lee el informe antes de trasladar los controladores y servicios propios. [Migration CLI](/es/migrate/tool/)

Elige una ruta y anota su URL, el componente, la llamada a la API y el camino de vuelta. Guarda respuestas de prueba para carga, resultados, lista vacía y error. Anota cuándo una visita empieza con un filtro vacío y cuándo debe recuperar el anterior.

| Grabación | Ejemplo de lista de pedidos |
| --- | --- |
| Entrada | Abra `/orders/` a través de un enlace de menú y directamente por URL |
| Datos | Mismo contrato de lista y accesorios, incluyendo una respuesta vacía y un error |
| Estado | Mantenga el filtro actual al regresar de los detalles. Abra una nueva instancia de lista con un filtro vacío. |
| Verificación | Introduzca `summary` , abra el único partido y regreso. Compruebe el teclado, el enfoque y los resultados vacíos. |
| Rollout | Envíe una ruta al nuevo host con un retroceso a la aplicación original. |

Mantén el contrato de la API y de autenticación para el prototipo. En la web, dirige solo esa URL al nuevo entorno. Deja React y FFCrate en raíces separadas. [Migración incremental de Next.js](https://nextjs.org/docs/app/guides/migrating/from-vite)

En React Native, ejecuta un prototipo aparte o integra la escena mediante `ffcrate-brownfield::Embedded`. El entorno proporciona la superficie y reenvía entradas y comandos. Prueba teclado, tacto y ciclo de vida en las dos plataformas de destino. [FFCrate Brownfield](/es/api/#ffcrate-brownfield)

## Relaciona las API de React {#map-the-code}

Guarda la consulta y la lista original. Calcula las filas visibles y su número a partir de esos datos al renderizar. [Pensando en React](https://react.dev/learn/thinking-in-react) · [Valores derivados en React](https://react.dev/learn/you-might-not-need-an-effect)

| Reacción | FFCrate |
| --- | --- |
| JSX y utiles | Usa `view!` y pon las expresiones Rust entre llaves. |
| `useState` y `useReducer` | Uso `let value = use_state(initializer)` in `#[component]` for a local value and `Scene::update` for transitions that belong to the screen. |
| `useMemo` y `useEffect` | Cache an expensive calculation with `let result = use_memo(dependencies, compute)`. Subscribe with a `use_effect(dependencies, setup)` statement and return cleanup. |
| `useContext` y tiendas externas | Usa `Context<T>` en el árbol, `Services` para adaptadores y `use_sync_external_store` para instantáneas del almacén. |
| Referencias y `useImperativeHandle` | Usa `use_ref` para datos mutables, `ElementRef` para comandos del nodo y `ImperativeRef` para la API de un hijo. |
| React Router, Next.js y Expo Router | Compila la tabla de rutas con `file_routes!`. Conserva el estado de cada visita en `NavigationStack`. Porta aparte la carga de datos y el inicio de sesión. |
| `Suspense` y carga de datos | Put the loading view in `<Suspense fallback={…}>` and call `resource.read()?` inside its child. Keep each reply tied to the resource for its request. |
| CSS, Tailwind y vistas nativas | Usa propiedades tipadas y clases comprobadas. Prueba el foco y la integración del sistema en cada entorno. |

Usa el identificador de registro para una fila y otra clave para cada visita a la pantalla. Al volver, esa clave permite recuperar el borrador de la instancia que ya existía. [Reaccionar la preservación del estado](https://react.dev/learn/preserving-and-resetting-state) · [FFCrate estado y efectos](/es/guides/hooks/)

## Port el filtro de pedido

La versión React recibe los pedidos y guarda la consulta en el estado del componente. Cada fila usa el identificador del registro como clave.

```tsx
import { useState } from "react";

type Order = { id: number; title: string };

export function Orders({ orders }: { orders: Order[] }) {
  const [query, setQuery] = useState("");
  const needle = query.trim().toLowerCase();
  const visible = orders.filter(({ title }) => title.toLowerCase().includes(needle));

  return (
    <section>
      <label>
        Find orders
        <input value={query} onChange={(event) => setQuery(event.target.value)} />
      </label>
      <p>{visible.length} of {orders.length} orders</p>
      {visible.length === 0 ? (
        <p>No matching orders</p>
      ) : (
        <ul>{visible.map((order) => <li key={order.id}>{order.title}</li>)}</ul>
      )}
    </section>
  );
}
```

En la versión Rust, el campo envía `ActionKind::Change`. `Scene::update` guarda la consulta y `Scene::view` filtra las filas. La clave del campo se mantiene al cambiar el valor.

```rust
use ffcrate::{
    Action, ActionKind, Model, Node, Scene, View, WindowCommand, WindowSpec,
    desktop::Application, view,
};

const QUERY: &str = "orders.query";
const QUERY_FIELD: u64 = 20;
const QUERY_CHANGED: u64 = 21;

struct Order {
    id: u64,
    title: &'static str,
}

const ORDERS: &[Order] = &[
    Order { id: 501, title: "Review the design" },
    Order { id: 502, title: "Check the draft" },
    Order { id: 503, title: "Prepare the summary" },
];

struct OrderList;

impl Scene for OrderList {
    fn view(&self, model: &Model, _: &View) -> Node {
        let query = model.get(QUERY);
        let needle = query.trim().to_lowercase();
        let visible: Vec<_> = ORDERS.iter()
            .filter(|order| order.title.to_lowercase().contains(&needle))
            .collect();
        let summary = format!("{} of {} orders", visible.len(), ORDERS.len());
        let rows = if visible.is_empty() {
            view! { <Text text="No matching orders" /> }
        } else {
            let items: Vec<_> = visible.into_iter().map(|order| {
                view! { <Text key={order.id} text={order.title} /> }
            }).collect();
            view! { <View gap={6.0}>{items}</View> }
        };

        view! {
            <View class="p-6 gap-3 bg-canvas">
                <Field key={QUERY_FIELD} action={QUERY_CHANGED} label="Find orders" value={query} />
                <Text text={summary}/>
                {rows}
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        if action.id == QUERY_CHANGED && action.kind == ActionKind::Change {
            model.set(QUERY, action.value.as_str());
        }
    }
}

fn main() -> Result<(), String> {
    Application::new(OrderList).run(WindowSpec::new("Orders", "orders", 480, 320))
}
```

El ejemplo Rust del repositorio funciona en macOS y Windows con las características predeterminadas de Cargo. Ejecútalo desde el repositorio de FFCrate.

```sh
cargo run --locked --offline --example order_filter
```

Con la consulta vacía aparecen los tres pedidos. Escribe `summary` para encontrar Prepare the summary y `123` para ver la lista vacía. Si puedes abrir varias listas, guarda la consulta con las claves de ventana y visita. Ponla en la URL si un enlace compartido debe recuperarla.

## Verificar la nueva ruta antes de la salida

Ejecuta ambas versiones con las mismas respuestas. Escribe, guarda un borrador, abre el detalle y vuelve usando el teclado. Usa `ffcrate-testkit` para reproducir los pasos e inspeccionar nombres y acciones accesibles. Repite el flujo en una ventana real. [FFCrate Testkit](/es/api/#ffcrate-testkit) · [Verificar la UI del CLI](/es/agents/#verify)

En la web, abre directamente la URL SSR. Comprueba que la primera vista Wasm usa los mismos datos y claves que el HTML. Prueba recargar, volver y abrir la ruta sin conexión. Si cambia el origen, comprueba el inicio de sesión y los borradores allí. [Exportación web y estática](/es/guides/web/) · [React hidratación](https://react.dev/reference/react-dom/client/hydrateRoot)

En móvil, comprueba el teclado del sistema, los permisos y la apertura desde un enlace profundo. Incluye Atrás de Android. En escritorio, prueba foco, atajos y acciones de ventana.

Cambia la ruta cuando la entrada directa y el flujo principal funcionen en cada destino. Antes de habilitar la reversión, verifica que la versión anterior entiende los datos escritos por la nueva. [Estructura del proyecto](/es/guides/project-structure/)
