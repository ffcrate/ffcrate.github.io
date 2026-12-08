# React Native Gesture Handler → FFCrate

Biblioteca · Cobertura parcial

6,810 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/software-mansion/react-native-gesture-handler)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Gesture.Pan, activeOffsetX/Y, failOffsetX/Y` | `GestureDetector, GestureConfig` |
| `Gesture.Tap, LongPress, onFinalize` | Pan/Tap/LongPress y ActionKind |
| `Simultaneous, Race, Exclusive, Manual` | GestureConfig reglas y máquina personalizada |

## Porta la función

Eliminar los reconocerores en GestureConfig, establecer explícitamente los ejes, límites permitidos, multi-touch, prioridades y fases activas. Para gesto manual, ensamblar la máquina por encima de los eventos punteros.

### Drag along one axis

Port the Pan gesture using the official range and translation rules. Set an X activation range, a Y failure range and one pointer. Apply total translation to the position saved at the previous successful drop. [Gesture Handler 2.x · Pan gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/2.x/gestures/pan-gesture/)

```tsx
import { Gesture, GestureDetector, GestureHandlerRootView } from "react-native-gesture-handler";
import Animated, { useAnimatedStyle, useSharedValue } from "react-native-reanimated";

export function DragCard() {
  const x = useSharedValue(0);
  const origin = useSharedValue(0);
  const pan = Gesture.Pan()
    .activeOffsetX([-12, 12])
    .failOffsetY([-10, 10])
    .maxPointers(1)
    .onUpdate(event => { x.value = origin.value + event.translationX; })
    .onFinalize((event, success) => {
      if (success) origin.value += event.translationX;
      x.value = origin.value;
    });
  const position = useAnimatedStyle(() => ({ transform: [{ translateX: x.value }] }));

  return <GestureHandlerRootView style={{ flex: 1 }}>
    <GestureDetector gesture={pan}>
      <Animated.View style={[{ width: 64, height: 64, backgroundColor: "steelblue" }, position]} />
    </GestureDetector>
  </GestureHandlerRootView>;
}
```

`drag_horizontal.rs`

```rust
use ffcrate::{ActionKind::*, Gesture, Node, component, gesture_config, hooks::Scope, view};

#[component]
fn drag_horizontal(cx: &mut Scope<'_>) -> Node {
    let origin = use_state(|| 0.0f32);
    let offset = use_state(|| 0.0f32);
    let pan = on([PanMove, PanEnd, Cancel], |e| {
        let committed = *origin.get();
        let x = if e.action.kind == Cancel {
            committed
        } else {
            committed + e.action.delta.x
        };
        offset.set(e, x);
        if e.action.kind == PanEnd {
            origin.set(e, x);
        }
    });
    let config = gesture_config!(pan_activation_x: [-12.0, 12.0], pan_failure_y: [-10.0, 10.0], max_pointers: 1);
    view! {
        <GestureDetector action={pan} gestures={Gesture::PAN} gesture_config={config}
            translate={(*offset.get(), 0.0)} class="w-16 h-16 bg-blue-500"/>
    }
}
```

**Verifica los cambios**

Move 8 points horizontally, then past 12. Try moving over 10 points vertically first. Drag again after a successful drop and cancel an active gesture. The card returns to its last committed position on cancel.

### Pulsa, gesto largo y manipuladores

Para un simple clic, use Pressable. Durante mucho tiempo, pase la acción dedicada y una respuesta separada a la cancelación.

`pressable.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

**Verifica los cambios**

Realice el grifo habitual, sujetando y arrastrando fuera de la zona.

[Referencia del ejemplo](/es/components/pressable/)

### Competencia y gestos complejos

Haga una tabla de competidores, fases, capturas de puntero y cancelaciones. Traducir sus propias combinaciones como un autómata sobre eventos.

`gesture_detector.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

**Verifica los cambios**

Presione el segundo dedo y cancele el gesto cerrando la ventana, compruebe exactamente un resultado.

[Referencia del ejemplo](/es/components/gesture-detector/)

## Comprueba el resultado

Comprobar la competencia Pan/Tap, cancelación Modal Window, cuenta puntero, transforma coordenadas y pérdida puntero.

## Qué admite FFCrate

La semántica de las combinaciones y el conjunto de eventos de plataforma se verifican en cada host. el código JS de los manipuladores es reescrito.

[Documentación de FFCrate](/es/libraries/gestures/) · [Fuente primaria](https://docs.swmansion.com/react-native-gesture-handler/)
