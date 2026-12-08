# React Native Reanimated → FFCrate

Biblioteca · Cobertura parcial

11,119 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/software-mansion/react-native-reanimated)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useSharedValue, useDerivedValue` | Valores de alcance, use_derived , mensajes de empleados |
| `useSharedValue, withTiming` | `Transition::new, Animate::Width` |
| `runOnUI, runOnJS, useAnimatedReaction` | `Worklet, StoreSignal, ActionKind` |

## Porta la función

Anota dónde se escribe y se lee cada valor compartido. Porta tiempos y parámetros de resorte a Motion y pasa mensajes con propiedad entre hilos.

### Valores compartidos y dependencias reactivas

Guardar qué hilo tiene el valor y quién publica la imagen. El valor derivado en la interfaz de usuario puede ser recalculado de la imagen.

`use_derived.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

**Verifica los cambios**

Cambiar la fuente durante la animación y comparar la pose final.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Animate a growing bar

The first animation lesson changes width through a shared value. Here the press updates the target width and a transition animates the keyed node to it. Keep the key and retarget during the animation. [Reanimated · Your First Animation](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/your-first-animation/)

```tsx
import { Button, View } from "react-native";
import Animated, { Easing, useSharedValue, withTiming } from "react-native-reanimated";

export function GrowBar() {
  const width = useSharedValue(80);
  const goal = useSharedValue(80);
  function grow() {
    goal.value = Math.min(goal.value + 32, 240);
    width.value = withTiming(goal.value, { duration: 300, easing: Easing.linear });
  }
  return <View style={{ alignItems: "flex-start", gap: 12 }}>
    <Animated.View style={{ width, height: 32, borderRadius: 4, backgroundColor: "steelblue" }} />
    <Button title="Grow" onPress={grow} />
  </View>;
}
```

`animate_width.rs`

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn animate_width(cx: &mut Scope<'_>) -> Node {
    let width = use_state(|| 80.0f32);
    let grow = on_press(|e| width.update(e, |value| (value + 32.0).min(240.0)));
    let timing = Transition::new(Animate::Width, 300).easing(Easing::Linear);
    view! {
        <View class="gap-3 items-start">
            <View key={cx.action("bar")} class="h-8 rounded bg-accent"
                  width={*width.get()} transition={timing}/>
            <Button action={grow} label="Grow"/>
        </View>
    }
}
```

**Verifica los cambios**

Press Grow twice before the first animation completes. The bar should grow from its current displayed width and stop at the newest target.

### Worklet and return of results

Registrar un programa Rust con el host. Pase la carga útil de propiedad y aplicar el resultado al estado en la escena.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

En la interfaz de usuario, presione el botón durante el cálculo y compruebe la cancelación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Interrumpe una animación iniciada por arrastre y arráncala en sentido contrario. Compara el cambio, la posición final y el comportamiento con movimiento reducido.

## Qué admite FFCrate

Porta los worklets de Reanimated a Rust y reproduce las dependencias de valores compartidos que usa la animación. FFCrate tiene sus propias API de animación y workers.

[Documentación de FFCrate](/es/libraries/animation/) · [Fuente primaria](https://docs.swmansion.com/react-native-reanimated/)
