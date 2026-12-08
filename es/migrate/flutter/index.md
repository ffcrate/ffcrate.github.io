# Flutter → FFCrate

Porta un flujo de widgets y compara diseño, foco y estado de ruta con la aplicación Flutter.

## Migration examples

- [Generate the next word pair](/es/migrate/flutter/word-pair/index.md)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Parámetros y elementos hijos de widgets

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
  );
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

### Restricciones, flex y grid

Mide los diseños que usa la aplicación en Flutter. Configura los límites, el crecimiento, la reducción y el salto en `View`. Compara cómo se ajustan los hijos.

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

Compara una etiqueta larga en una fila con anchos de 320 y 1024 píxeles lógicos.

[Referencia del ejemplo](/es/libraries/layout/)

### Estado del componente y limpieza

Guarda el estado en un espacio con nombre mediante `use_state`. Configura las suscripciones en `use_effect` y devuelve la limpieza de los recursos que Flutter liberaría en `dispose`.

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

Abre dos instancias. Cambia un valor y cierra ambas. Comprueba que sus estados sean independientes y que las dos suscripciones se cancelen.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Edición de texto y foco

Mantén el borrador separado del valor guardado. Envía comandos de foco y selección al campo mediante `ElementRef`.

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

Mueve el foco con un botón, selecciona texto y prueba los comandos de edición del host.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Desplazamiento y listas largas

Elige un contenedor de desplazamiento y una estrategia de altura de filas. Conserva el registro visible al añadir datos. Traslada de forma explícita cada comportamiento de sliver del que dependa la pantalla.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Verifica los cambios**

Carga otra página, sal de la lista y vuelve. Comprueba que se restauren el registro y la posición de desplazamiento correctos.

[Referencia del ejemplo](/es/components/virtual-rows/)

### Navegación y restauración del estado

Asigna un estado a cada entrada de la pila. Gestiona Atrás del sistema, los borradores sin guardar y los resultados de pantallas cerradas en el modelo de navegación.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Verifica los cambios**

Abre el mismo elemento dos veces y modifica ambos borradores. Cierra la pantalla superior y comprueba que la primera conserve su borrador.

[Referencia del ejemplo](/es/libraries/routing/)

### Resultados asíncronos y flujos

Representa de forma explícita la espera, el éxito y el error. Para un flujo de cambios, ofrece una instantánea actual y una suscripción cancelable por el componente.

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

Renderiza la carga, el éxito y el error. Sal antes de que llegue la respuesta y comprueba que no cambie la siguiente pantalla.

### Complementos y accesibilidad

Enumera las solicitudes, las respuestas y los permisos de cada complemento. Asigna nombres accesibles, roles y acciones a los nodos y prueba el puente del host en el dispositivo de destino.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Deniega un permiso y revisa la interfaz. Usa un lector de pantalla para localizar y activar el control correspondiente.

181,582 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/flutter/flutter)

## Comparación con FFCrate

### Pantalla y salida

#### `Flutter`

Flutter construye pantallas con widgets de Dart. Los árboles de elementos y objetos de renderizado dirigen el diseño y dibujo de Flutter.

[Documentación del proyecto](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

FFCrate construye un árbol de nodos en Rust. Sus entornos nativos dibujan con Canvas. El entorno web genera HTML semántico y actualiza el DOM desde Wasm.

[Documentación de FFCrate](/es/libraries/web/)

### Trabajando con la plataforma

#### `Flutter`

El plugin Flutter transmite llamadas al host a través de canales de plataforma o FFI.

[Documentación del proyecto](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate ofrece plataforma Rust -APIs para archivos, ventanas, medios de comunicación y eventos del sistema en el gráfico Cargo de primera parte.

[Documentación de FFCrate](/es/api/)

### Restauración de pantalla

#### `Flutter`

Flutter utiliza llaves y mecanismos de restauración para almacenar el estado de la UI.

[Documentación del proyecto](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

En NavigationStack FFCrate , cada registro tiene su propia clave, borrador, historia de entrada y posición de desplazamiento.

[Documentación de FFCrate](/es/components/navigation-stack/)

## Anota el comportamiento original

Seleccione una pantalla con StatefulWidget, lista, formulario y plugin. Lock WidgetKey, ID de restauración, Navigator y canales de plataforma.

## Porta la vista

Deploy build() to Node, View, and Pressable. Deja un estado en Escena/ComponenteEscena. Limitaciones de medición, flex, área segura, semántica y enfoque en cada host.

## Datos y anfitrión

Extraer reglas de Dart y transferir entradas y resultados a Rust .Acceder a los límites del propietario de datos y del adaptador de plataforma antes de eliminar MethodChannel.

## Compara las dos versiones

Compare el primer marco, el desplazamiento y el texto con la escala de fuentes ampliada, vuelva a la pantalla y restaurar el borrador después del reinicio.

[Documentación del proyecto](https://docs.flutter.dev/resources/architectural-overview)

## Bibliotecas y herramientas

- [Lottie](/es/migrate/flutter/lottie/index.md)
- [Dio](/es/migrate/flutter/dio/index.md)
- [Bloc / flutter_bloc](/es/migrate/flutter/flutter-bloc/index.md)
- [FlutterFire / Firebase](/es/migrate/flutter/flutter-firebase/index.md)
- [Riverpod](/es/migrate/flutter/riverpod/index.md)
- [Proveedor / CambioNotificador](/es/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/es/migrate/flutter/flutter-hooks/index.md)
- [Drift](/es/migrate/flutter/drift/index.md)
- [Freezed](/es/migrate/flutter/freezed/index.md)
- [permission_handler](/es/migrate/flutter/flutter-permission-handler/index.md)
- [Rive](/es/migrate/flutter/rive/index.md)
- [flutter_test / integration_test](/es/migrate/flutter/flutter-test/index.md)
- [go_router](/es/migrate/flutter/go-router/index.md)
- [shared_preferences](/es/migrate/flutter/shared-preferences/index.md)
- [video_player](/es/migrate/flutter/flutter-video/index.md)
