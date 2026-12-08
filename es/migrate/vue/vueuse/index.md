# VueUse → FFCrate

Biblioteca · Necesita un adaptador

22,403 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vueuse/vueuse)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions , use_viewport , medidas de host |
| `useEventListener, useStorage, useDebounceFn` | use_effect , tienda, temporizador de aplicaciones |

## Porta la función

Divide composables en las suscripciones de host, compute y capacidades solo para navegadores. Para cada usoEventListener/useStorage/useMediaQuery, pregunte al propietario, implementación y descrédito.

### Ventana, mirador y mediciones

Para soluciones de espacio de trabajo, utilice tamaños de ventana, para las funciones de los medios de navegador, proporcionar un adaptador separado.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**Verifica los cambios**

Compruebe el recuadro de tamaño sin un tamaño negativo intermedio.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Medios de comunicación, eventos y limpieza

Mueva sus composables a sus vidas. Grabar eventos a través de la limpieza; debounce cuando no montado.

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

Cierre la pantalla antes de que el temporizador se activa y compruebe por ningún efecto.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe la suscripción de reingreso, limpieza, SSR sin objetos de ventana, y dispositivos desconocidos.

## Qué admite FFCrate

Las utilidades de VueUse son compatibles individualmente con un gancho, módulo del sistema o código propietario.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://vueuse.org/guide/)
