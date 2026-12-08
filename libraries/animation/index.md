# Animations

Animate property changes and press feedback with shared timing and easing.

Platforms — macOS · Windows · Web.

`Transition` specifies a property, duration and easing curve. The native renderer samples the value as it draws, and the DOM renderer uses CSS transitions.

Transitions honor the reduced-motion preference. To play a design asset, load Lottie or dotLottie and render frames inside the scene. [Lottie migration](/migrate/react-native/lottie/)

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Controls, press Advance and turn on Loading effect. In the Native Storybook the latitude of the left panel is also animated.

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

## Usage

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

### Transitions

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) Specifies property and duration in milliseconds.
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) - Available animated properties.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) - Interpolation curve shape.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) - Switching to the node.

### Interactive response

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) Adds a visual response to the press.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) - Includes the anticipation effect.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) - Informs the native renderer of the preference for movement.

## Limitations

- Interpolation is applied when the same nodes receive a new value of properties. Native Canvas and DOM take into account the preference of reduced movement.
