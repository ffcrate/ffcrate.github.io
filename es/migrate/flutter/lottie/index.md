# Lottie → FFCrate

Biblioteca · Cobertura parcial

32,786 GitHub · estrellas de lote de hierba a 2026-12-04. [Fuente del indicador](https://github.com/airbnb/lottie-web)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## Porta la función

Abre JSON de Lottie o TGS con `Lottie::parse`. Para un archivo dotLottie, elige una composición con `DotLottie::animation`. Habilita `lottie` para mostrar un fotograma en la escena.

### Carga una composición y toma un fotograma

Analiza el archivo una vez y conserva la composición en la aplicación. Usa `Lottie::parse_with_assets` si el JSON hace referencia a archivos que proporciona tu cargador de recursos. Pasa el fotograma actual a la vista.

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**Verifica los cambios**

Abre una composición incluida en el archivo y compara el primer fotograma, uno intermedio y el último con el reproductor original.

### Conserva la posición y trata los efectos no compatibles

Usa `Playback` para el segmento y el tiempo transcurrido. En dotLottie 2, selecciona un tema con nombre mediante `animation_with_theme`. Conserva el fotograma al cambiar de tema. Si `unsupported()` informa de un efecto necesario, proporciona un recurso ya renderizado para esa composición.

**Verifica los cambios**

Pausa en un marcador, cambia de tema y reanuda. Comprueba que el fotograma sigue en el mismo segmento.

## Comprueba el resultado

En la historia Animation, reproduce Orbit, ponlo en pausa y pulsa Step. Cambia la paleta y comprueba que el número de fotograma se mantiene. Compara tu composición en los mismos fotogramas de ambos reproductores.

## Qué admite FFCrate

El renderizador admite formas 2D, degradados, máscaras, mates, imágenes PNG y glifos de texto exportados. Los efectos avanzados de After Effects, las expresiones y las máquinas de estados de dotLottie requieren otra solución. Consulta Lottie::unsupported y compara los fotogramas antes de publicar.

[Documentación de FFCrate](/es/libraries/animation/) · [Fuente primaria](https://lottie.github.io/lottie-spec/1.0.1/)
