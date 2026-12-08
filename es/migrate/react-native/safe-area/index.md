# reaccion-native-safe-area-context → FFCrate

Biblioteca · Se puede mover

2,772 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/AppAndFlow/react-native-safe-area-context)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## Porta la función

Traducir el proveedor y los ganchos insets a la imagen FFCrate de la zona segura. Pase los bordes ya utilizados a los árboles anidados y agregue la indentación una vez.

### Frontera de la zona segura

Compruebe dónde el sistema operativo o padre ya ha consumido el borde. Agregue sólo los insets restantes y su propio relleno.

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**Verifica los cambios**

Compruebe la zona superior con el corte y sin doble indentación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Primer marco y giro

Antes de la primera medición, utilice el retroceso elegido. Después de girar, tome una imagen consistente si la decisión depende tanto del tamaño como de la orientación.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Verifica los cambios**

Compare la entrada fría, la rotación y el cambio de tamaño del sistema de texto.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe el primer cuadro, la vuelta, el corte de pantalla y el teclado. Compare separadamente la instantánea al host.

## Qué admite FFCrate

La distribución de las indentaciones entre el sistema y los paneles propios se determina por la aplicación.

[Documentación de FFCrate](/es/api/#ffcrate-safe-area) · [Fuente primaria](https://appandflow.github.io/react-native-safe-area-context/)
