# Principios sólidos → FFCrate

Biblioteca · Necesita un adaptador

1,580 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/solidjs-community/solid-primitives)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect , limpieza y tienda |

## Porta la función

Identificar los primitivos del navegador usados. Suscripciones y manipuladores de red se conectan al propietario de la escena, limpiar el movimiento de computación a la memo.

### Primitivos de medición y redimensionamiento

Para el diseño de la ventana, utilice la medición del espacio de trabajo. Observe las dimensiones del elemento en el diseño adecuado del host.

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

Cambiar el tamaño de la ventana dos veces y comprobar el modo compacto.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Almacenamiento, eventos y alcance

Seleccione los primitivos del ciclo de vida que desee, y mueva la suscripción junto con la limpieza. Recordar ajustes persistentes en una acción separada.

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

Eliminar el componente y repetir el evento externo.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Comprueba la limpieza al salir de la ruta, la re-suscripción y el comportamiento en la SSR.

## Qué admite FFCrate

Fuentes vinculadas a las API del navegador, cheque por host y transferencia por separado.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://primitives.solidjs.community/)
