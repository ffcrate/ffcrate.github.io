# Bewegung FFCrate

Bibliothek · Teilabdeckung

36.057 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/motiondivision/motion)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | Präsenz, Held, stabile Schlüssel |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## Funktion portieren

Separate Gesten, Übergänge, Layout und Präsenz: Übertragen von Eigenschaften in Motion/Pose/Timing, gemeinsames Layout in Hero, Mount/Unmount in Lifecycle-Animation.

### Animate, Varianten und Übergänge

Notieren Sie sich Ihre anfängliche und endgültige Haltung, Dauer und Lockerung. Wenn Sie Ihr Ziel ändern, messen Sie Ihre Bewegung von Ihrer aktuellen Position aus.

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

**Änderungen überprüfen**

Unterbrechen Sie den Übergang in der Mitte und ändern Sie das Ziel.

[Referenz zum Beispiel](/de/libraries/animation/)

### AnimatePresence und Shared Layout

Verknüpfen Sie die Pflege mit dem Lebenszyklus der Schicht und dem gemeinsamen Objekt mit einer stabilen Identität. Die Animation des Verschwindens erfordert, dass Sie den Knoten für den Übergang behalten.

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

**Änderungen überprüfen**

Schließen und öffnen Sie sofort die Ebene, überprüfen Sie das Fehlen einer unnötigen Installation.

[Referenz zum Beispiel](/de/libraries/layers/)

### Drag, Bewegungswerte und reduzierte Bewegung

Beschreiben Sie in der Geste die Grenzen und den Besitzer des Scrollens, in der Animation, Interpolation und Beendigung.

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

**Änderungen überprüfen**

Langsam diagonal ziehen, abbrechen und mit reduzierter Bewegung wiederholen.

[Referenz zum Beispiel](/de/components/gesture-detector/)

## Ergebnis prüfen

Überprüfen Sie das Gegenteil in der Mitte des Übergangs, die Fertigstellung bei der Änderung der Route und reduzierte Bewegung.

## Was FFCrate unterstützt

Der Motor benötigt manuelle Übertragung von Timings, Messungen und MotionValue.

[FFCrate-Dokumentation](/de/libraries/animation/) · [Primärquelle](https://motion.dev/docs/react-layout-animations)
