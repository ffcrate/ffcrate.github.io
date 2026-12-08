# Gestos

Reconoce pulsaciones, arrastres y gestos multitáctiles. Combina reconocedores y maneja las fases que necesita la escena.

Plataformas — macOS · Windows · Web.

Los reconocedores manejan toques, pulsaciones largas, arrastres, deslizamientos, pellizcos y giros. Configura los umbrales y qué fases envían acciones.

Deja que los reconocedores funcionen juntos o compitan por la entrada. Para un gesto propio, combina eventos del puntero o las fases de un arrastre.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Revisa los gestos en la zona de indicador y limitaciones de movimiento horizontal.

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         height={98.0} padding={14.0} radius={10.0}
                         background_role={ColorRole::AccentSoft}>
            <Text wrap={true} text={label}/>
        </GestureDetector>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         class="p-3 bg-accent-soft rounded-lg" height={80.0}>
            <Text text={label}/>
        </GestureDetector>
    }
}
```

## Rust API

### Reconocimiento

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) - Prensa, sartén, pellizco, vuelta, rápido enrollado y enrollador.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) - Reconoce gestos de eventos punteros.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) Limits on activación, velocidad, dirección y número de punteros.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) Reconocimiento simultáneo o competitivo.

### Fases y eventos

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) Moving, velocidad, escala, ángulo y fase.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) Acción separada para el gesto seleccionado y la fase.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) - Suscripción al flujo bruto del puntero.

## Limitaciones

- Para comprobar la animación, utilice un dispositivo sensorial. En caso de conflicto de pan y girar, ajuste las limitaciones de los átomos.
