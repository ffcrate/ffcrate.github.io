# Ionic / Capacitor → FFCrate

Porta una página Ionic y asigna las llamadas a plugins de Capacitor a los servicios del dispositivo compatibles.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | NavigationStack, file_routes!, modelo de pestaña |
| `Capacitor plugins, registerPlugin` | Solicitud/Reply, Adaptador de Plataforma |
| `Capacitor webDir, service worker` | FFCrate Web, Exportación y Efectivo Sin conexión |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Componentes y eventos iónicos

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**Verifica los cambios**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### IonRouterOutlet, pestañas y Volver

Retire las reglas para guardar la pila de cada ficha y hardware Retroceder. Las URL externas se desmontan independientemente de la pestaña.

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

Volver a la pestaña previamente abierta y comprobar que el borrador y la historia se conservan.

[Referencia del ejemplo](/es/libraries/routing/)

### Capacitor and Native Operations

Compare los métodos del plugin a los hosts y permisos de destino, guarde su puente como una aplicación al host si la operación no está en el núcleo.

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

Compruebe el lanzamiento en el navegador sin el plugin nativo y en el dispositivo con él.

### PWA, activos web y fuera de línea

Separar SSR, recursos sin conexión y configuración nativa de shell. La prueba offline debe comenzar con la instalación exitosa de la versión correcta de los recursos.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Verifica los cambios**

Ejecute la página principal, vuelva a abrirse sin conexión y compruebe la autorización cuando devuelva la red.

[Referencia del ejemplo](/es/libraries/web/)

52,788 GitHub · Ionic Framework stars at 2026-12-04. [Fuente del indicador](https://github.com/ionic-team/ionic-framework)

## Comparación con FFCrate

### Interfaz en hosts móviles

#### `Ionic / Capacitor`

Ionic utiliza componentes web y CSS en un navegador o aplicación híbrida.

[Documentación del proyecto](https://ionicframework.com/docs)

#### FFCrate

FFCrate le da al navegador un árbol DOM semántico, y el nativo alberga una escena Rust común para Canvas, entrada local y ventanas.

[Documentación de FFCrate](/es/libraries/core/)

### Plug-ins de sistema

#### `Ionic / Capacitor`

Capacitor da acceso al código web a las APIs del sistema a través de plugins de host.

[Documentación del proyecto](https://capacitorjs.com/docs)

#### FFCrate

FFCrate proporciona tipos Rust para resoluciones, medios de comunicación y eventos de ciclo de vida. Construir sistemas comprueba las entradas de manifiesto necesarias para cada sistema operativo.

[Documentación de FFCrate](/es/api/#ffcrate-system)

## Anota el comportamiento original

Incluir plugins, enrutamiento/outlet, área segura, URL de esquemas y uso de CSS Shadow DOM. Tenga en cuenta que las características dependen de WebView.

## Porta la vista

Poner elementos iónicos en la vista, campos, portales y pilas. Dejar el HTML externo en WebView si es necesario. Al comparar, registrar áreas anidadas de desplazamiento y escapar/back.

## Datos y anfitrión

Traducir consultas a la plataforma desde la JS promete al módulo o adaptador FFCrate, comprobando los derechos y tipos de resultados. Guardar el origen si migra el estado del navegador.

## Compara las dos versiones

En iOS / Android, compruebe el teclado, vuelva de la cámara, Enlace/Intent y permisos. En la web, SSR y visibilidad de la forma después de la limpieza del caché.

[Documentación del proyecto](https://ionicframework.com/docs)

## Bibliotecas y herramientas

- [Tailwind CSS](/es/migrate/ionic/tailwind/index.md)
- [React Router](/es/migrate/ionic/react-router/index.md)
- [Capitán.](/es/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/es/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/es/migrate/ionic/expo-file-system/index.md)
- [Router angular](/es/migrate/ionic/angular-router/index.md)
- [Cámara Expo](/es/migrate/ionic/expo-camera/index.md)
