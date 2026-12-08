# GSAP → FFCrate

Biblioteca · Cobertura parcial

31,767 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/greensock/GSAP)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | Motion, Timing, secuencia de fases |
| `context.revert, ScrollTrigger, matchMedia` | rollo, puerto de vista, efecto de ciclo de vida |

## Porta la función

Reemplazar las mediciones de DOM con coordenadas explícitas. Las parcelas de ScrollTrigger coinciden con el puerto de visión y los eventos de desplazamiento.

### Línea de tiempo, desdeTo y gestión

Descomponer la línea de tiempo en posturas y retrasos. Especifique cómo se calcula el inicio cuando cancele o revierta.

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

Reinicie la transición en el medio y asegúrese de que es continua.

[Referencia del ejemplo](/es/libraries/animation/)

### ScrollTrigger y limpieza

Enlace de progreso a la compensación real. Suscripciones y animaciones claras al desmontar y cambiar las condiciones.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Verifica los cambios**

Desplazarse, redimensionar y volver a su posición anterior.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compare buscar, revertir, completar los callbacks y marcos en el mismo cronograma con movimiento reducido.

## Qué admite FFCrate

Los plugins de JS GSAP y DOM disparan desplazamiento requieren transferencia separada.

[Documentación de FFCrate](/es/libraries/animation/) · [Fuente primaria](https://gsap.com/docs/v3/)
