# Animaciones

Anima cambios de propiedades y la respuesta a pulsaciones con tiempos y curvas de interpolación compartidos.

Plataformas — macOS · Windows · Web.

`Transition` define la propiedad, la duración y la curva. El renderizador nativo calcula el valor al dibujar. El renderizador DOM usa transiciones CSS.

Las transiciones respetan la preferencia de movimiento reducido. Para reproducir un recurso de diseño, carga Lottie o dotLottie y dibuja sus fotogramas en la escena. [Migración de Lottie](/es/migrate/react-native/lottie/)

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En Controls, haga clic en Avance y aplique el efecto de carga. En el nativo Storybook también se anima la anchura del panel izquierdo.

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

### Transitorios

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) Especifica la propiedad y la duración en milisegundos.
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) - Propiedades de animación disponibles.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) - Forma curva de interpolación.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) - Cambia al nodo.

### Respuesta interactiva

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) Añade una respuesta visual a la prensa.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) - Incluye el efecto de anticipación.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) - Informa al renderizador nativo de la preferencia por el movimiento.

## Limitaciones

- La interpolacin se aplica cuando el mismo núcleo recibe un nuevo valor de propiedad. El nativo Canvas y DOM tienen en cuenta la preferencia de movimiento reducido.
