# Vista previa de dispositivos

Prueba el diseño, la entrada y las áreas seguras en el navegador con perfiles de macOS, Windows, iOS y Android.

Plataformas – Web · perfiles de macOS, Windows, iOS y Android.

La vista previa ejecuta la escena en Wasm y la dibuja en Canvas. El perfil proporciona el tamaño visible y los márgenes de área segura.

Prueba botones, desplazamiento, texto y gestos en el navegador. Comprueba los servicios del sistema y el renderizado nativo en el dispositivo de destino.

## Inicio rápido

Rust wasm32-unknown-unknown · de la raíz repositorio

```sh
./scripts/build-docs.sh
```

Abre /preview/ en el servidor de documentación. Seleccione la escena, el perfil y la orientación. La zona de escena se conta por el dispositivo seleccionado.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### Profiles

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html) Plataforma Perfiles y Área Libre de Canvas.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) - Retrato y colocación del paisaje.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) Calcula el espacio de trabajo teniendo en cuenta el área segura.

### Host y eventos

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) Dibujo y aplicación de efectos después de la instalación.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) Transferencia de eventos de usuario y plataforma.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) Actualizar las preferencias de perfil, tema y movimiento.

## Limitaciones

- Canvas dibuja el árbol FFCrate en la geometría del perfil seleccionado. Los diálogos de sistema, el comportamiento de los sensores de hardware y la precisión de las letras de sistema se verifican en el sistema operativo objetivo.
