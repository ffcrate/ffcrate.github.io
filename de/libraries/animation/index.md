# Animationen

Animiere Eigenschaftsänderungen und Druckfeedback mit gemeinsamer Dauer und Beschleunigungskurve.

Plattformen — macOS · Windows · Web.

`Transition` legt Eigenschaft, Dauer und Bewegungskurve fest. Der native Renderer berechnet den Wert beim Zeichnen. Der DOM-Renderer nutzt CSS-Übergänge.

Übergänge beachten die Einstellung für reduzierte Bewegung. Lade für eine vorhandene Animation Lottie oder dotLottie und rendere Einzelbilder in der Szene. [Lottie-Migration](/de/migrate/react-native/lottie/)

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Klicken Sie auf Advance und aktivieren Sie Loading effect. In der natürlichen Storybook wird auch die Breite des linken Panels animiert.

## JSX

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

## Verwendung

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={8.0}>
            <Spacer key={31} width={width} height={22.0} class="bg-accent rounded-lg"
                    transition={motion}/>
            <Button key={toggle} action={toggle} label="Change width"/>
        </Column>
    }
}
```

## Rust API

### Übergangs

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) Gibt Eigenschaft und Dauer in Millisekunden an.
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) - Verfügbare animierte Eigenschaften.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) - Form der Interpolationskurve.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) - Wechsel zum Knoten.

### Interaktive Antwort

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) Fügt eine visuelle Antwort auf die Presse hinzu.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) - Beinhaltet den Antizipationseffekt.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) - Informiert den nativen Renderer über die Präferenz für Bewegung.

## Beschränkungen

- Interpolation wird verwendet, wenn die gleiche Knochen eine neue Eigenschaft verdient. Natürliche Canvas und DOM berücksichtigen die Vorliebe der geringen Bewegung.
