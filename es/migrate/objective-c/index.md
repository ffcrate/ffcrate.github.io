# Objetivo-C → FFCrate

Porta la presentación de un controlador UIKit y deja sus callbacks de ciclo de vida en el entorno nativo.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `UIView, NSView, IBOutlet` | Nodo, Escena, ID de acción |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | Vista, alojamiento, vistapuerto |
| `UIViewController, NSViewController, NSObject` | Embedded, comandos de ventana, payload tipod |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db o tienda, importaciones versionadas |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Jerarquía de ventanas, vista y controles

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### Delegados, KVO y llamadas de acogida

Eliminar los objetivos conocidos y las acciones a los eventos de escena, los KVO externos a las revisiones y los disparos limpios. Eliminar la vigilancia cuando se desconectó.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Verifica los cambios**

Quitar el contenedor dos veces y comprobar una actualización para la notificación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Ajuste automático y puntos de medición

Retire el conjunto de restricciones en varios tamaños de ventana. Exprese el eje principal, tamaño mínimo y regla de desbordamiento.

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

Compruebe los dos locales, la firma larga y la escala cambiada.

[Referencia del ejemplo](/es/libraries/layout/)

### Embedding, delegados y datos nativos

Guardar el contenedor ObjC por encima de la escena incrustada, registrar la propiedad de los punteros y la traducción de datos en la frontera, y permitir comandos a un conjunto conocido.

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

Envíe un callback correcto y desconocido, compruebe el cierre del propietario.

### NSManagedObject and File Export

Decodifica el tipo antiguo en el lado ObjC y prepara una exportación neutral de valores y versiones.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Compruebe una versión desconocida, clave desaparecida, y volver a importar después de un accidente.

## Comparación con FFCrate

### Escena dentro de la aplicación

#### `Objective-C`

UIKit y AppKit tienen ventanas nativas, presentaciones y delegados.

[Documentación del proyecto](https://developer.apple.com/documentation/uikit)

#### FFCrate

Embedded le permite colocar una escena Rust en una superficie controlada por una aplicación existente.El delegado sigue siendo dueño de la ventana, y los eventos dentro de la escena se escriben.

[Documentación de FFCrate](/es/api/#ffcrate-brownfield)

### API de datos y sistemas

#### `Objective-C`

Los objetos Objective-C transmiten resultados a través de delegados y bloques de terminación.

[Documentación del proyecto](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

FFCrate puede dejar las solicitudes del sistema a la capa nativa y enviar valores listos al modelo común, el mismo código de dominio se utiliza en otros anfitriones.

[Documentación de FFCrate](/es/api/#ffcrate-system)

## Anota el comportamiento original

Busca propietarios de UIViewController/NSWindow, saldo ARC, delegados, cadenas selectoras/KVO y bloques de terminación de fondos.

## Porta la vista

Deje la navegación del anfitrión en el piloto y conecte el Embedded a la superficie controlada después de comprobar el FFI. Los delegados de los elementos prensados imaginan como Acción, la pantalla como Escena.

## Datos y anfitrión

Convertir NSString/NSData en UTF-8 y buffers de vida clara. Cualquier llamada de NSURLSession y antecedentes de datos básicos devuelve colas al propietario.

## Compara las dos versiones

Consulte NSNotificación después del cierre, intercepción de entrada del sistema, VoiceOver, re-creación del controlador, y sin filtraciones de puente.

[Documentación del proyecto](https://developer.apple.com/documentation/uikit)

## Bibliotecas y herramientas

- [Alamofire](/es/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/es/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/es/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/es/migrate/objective-c/appkit/index.md)
- [AVFoundation](/es/migrate/objective-c/avfoundation/index.md)
- [Datos básicos](/es/migrate/objective-c/core-data/index.md)
- [Metal](/es/migrate/objective-c/metal/index.md)
- [UIKit](/es/migrate/objective-c/uikit/index.md)
- [URLSession](/es/migrate/objective-c/urlsession/index.md)
