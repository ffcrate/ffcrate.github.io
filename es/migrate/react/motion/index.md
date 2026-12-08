# Motion → FFCrate

Biblioteca · Cobertura parcial

36,057 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/motiondivision/motion)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | Presencia, héroe, claves estables |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## Porta la función

Gestos separados, transiciones, diseño y presencia. Transfiere propiedades a Motion/Pose/Timing, distribución compartida a Hero, montaje/desmontaje a la animación del ciclo de vida.

### Animate, variantes y transiciones

Escribe tus posturas iniciales y finales, duración y alivio. Cuando cambies tu objetivo, mide tu movimiento desde tu posición actual.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Verifica los cambios**

Interrumpe la transición en el medio y cambie el objetivo.

[Referencia del ejemplo](/es/libraries/animation/)

### AnimatePresencia y diseño compartido

El apego al ciclo de vida de la capa, y el objeto común a una identidad estable. La animación de la desaparición requiere que usted mantenga el nudo para la transición.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Verifica los cambios**

Cerrar y abrir inmediatamente la capa, comprobar la ausencia de instalación innecesaria.

[Referencia del ejemplo](/es/libraries/layers/)

### Arrastre, valores de movimiento y movimiento reducido

En el gesto, describa los límites y el propietario del desplazamiento, en la animación, interpolación y cese. Considere la preferencia del sistema para el movimiento.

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

Poco a poco tire diagonalmente, cancelar y repetir con movimiento reducido.

[Referencia del ejemplo](/es/components/gesture-detector/)

## Comprueba el resultado

Revise el reverso en el centro de la transición, la terminación al cambio de ruta y el movimiento reducido.

## Qué admite FFCrate

El motor necesita transferencia manual de tiempo, mediciones y MotionValue.

[Documentación de FFCrate](/es/libraries/animation/) · [Fuente primaria](https://motion.dev/docs/react-layout-animations)
