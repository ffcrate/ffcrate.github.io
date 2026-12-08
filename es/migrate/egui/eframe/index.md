# eframe → FFCrate

Biblioteca · Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | escritorio: Aplicación y ventana |
| `Storage, App::save` | Imagen y tienda revisadas |

## Porta la función

Tome el eframe:: App::update en Escena y la estructura de dominio, CreaciónContexto al punto de montaje del host. Mueva la configuración de la ventana y las teclas de persistencia por separado.

### Lanzamiento, ventana y bucle de eventos

Transmitir el config de la plataforma y las propiedades de la ventana al host OS. Las funciones que el eframe lanzó en la actualización se transfieren a Escena.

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

Abre y restaura la ventana después del viento.

[Referencia del ejemplo](/es/libraries/desktop/)

### Preservación del estado eframe

Recoge sólo los ajustes personalizados, prepara la versión de exportación. Recrear los recursos nativos cuando se abre.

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

Abrir guardar la versión antigua y restaurar el diseño.

## Comprueba el resultado

Echa un vistazo a la rodaja a la demanda, arranque al principio, ahorro de estado, y algunas ventanas.

## Qué admite FFCrate

Los modos de eframe de Glow y wgpu no se conectan como backend de FFCrate.

[Documentación de FFCrate](/es/libraries/desktop/) · [Fuente primaria](https://docs.rs/eframe/latest/eframe/)
