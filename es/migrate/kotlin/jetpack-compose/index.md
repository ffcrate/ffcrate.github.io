# Jetpack Compose → FFCrate

UI-tulkit · Recubrimiento parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Características del Nodo, Vista y Contenido |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## Porta la función

Transfiera composables, Modificador de diseño/input semantics, y recuerdeGuardable a Nodo, GestureDetector, ganchos y instantáneas salvadas explícitas. Revise el plano, LazyColumn y los árboles de desplazamiento anidados individualmente.

### Composable y ranuras

Transmitir las entradas como valores Rust. Recibir al niño para el componente de ranura; guardar el ID de lista del modelo.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Compare la sustitución de dos líneas diferentes.

### Recomposición, recuerdo y efectos

Las ranuras son los nombres de los ganchos. Los efectos son el trabajo externo de compromiso, las dependencias son necesarias para volver a registrar.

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

Compruebe la re-creación con una nueva clave y el ciclo de vida del efecto.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Check TalkBack, RTL y Android Envíos traseros después de la recomposición y el turno.

## Qué admite FFCrate

AndroidView y las superficies incorporadas necesitan un adaptador nativo. Compose Runtime no funciona.

[Documentación de FFCrate](/es/libraries/layout/) · [Fuente primaria](https://developer.android.com/compose)
