# Divulgación

Expande o contrae una sección con un control etiquetado.

Plataformas - macOS , Windows , iOS , Android y la web.

[Controles Storybook](/playground/components/disclosure/) · [Ejemplo incorporado](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## Ejemplo

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## Métodos

- `new` ( `u64, u64, u64, label, content` ) — Header and bar keys, action, title and content.
- `open` ( `bool` ) — Estado gestionado de la divulgación.
- `duration_ms` ( `u32` ) — Duración de la divulgación, cierre y rotación.
- `enabled` ( `bool` ) — Gestiona la disponibilidad del encabezado para la acción.

### Divulgación y rotación

La altura de contenido y el mismo icono se animan. Repetida dirección de cambios de prensa en la posición actual. Con la preferencia del sistema para el movimiento reducido, la transición se completa inmediatamente.

### Situación y enfoque

Entrega el encabezado y las teclas de barra estables. `open` Durante el cierre, se mantiene el estado del contenido y sus elementos dejan de tomar foco y acción.

### acordeón

`Disclosure` en `Accordion` El propietario del estado elige si una sección o más están abiertas. Utilice las teclas separadas para los paneles anidados.

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
