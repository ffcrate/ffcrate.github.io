# Imagen de Expo → FFCrate

Biblioteca · Cobertura parcial

7,683,290 npm · descargas de imágenes de expo para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets y ffcrate-cache |

## Porta la función

Fuente diluida, marcador de posición, contenidoFit, reciclajeKey y cachePolicy. Guardar recursos con la clave de la versión, limitar el tamaño de la decodificación, mostrar su marcador de posición hasta que esté listo.

### Container, dimensions and fit

Guardar el contenedor, el ajuste y el punto de referencia. El titular del lugar está construido a la disponibilidad del recurso decodificado.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**Verifica los cambios**

La experiencia cubre, contiene y no está disponible URIs.

[Referencia del ejemplo](/es/components/image/)

### Efectivo, prefetch y cambio de fuente

La clave de la imagen descodificada depende del recurso y la conversión. Para una línea reutilizada, retire el estado de la descarga anterior.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**Verifica los cambios**

Deslice rápidamente a través de las tarjetas y asegúrese de que la foto de otra persona no flash.

## Comprueba el resultado

Compruebe el reemplazo de fuente al desplazamiento, carga de caché/offline, transparencia y escalado.

## Qué admite FFCrate

Los formatos BlurHash y decodificación están disponibles de diferentes maneras.

[Documentación de FFCrate](/es/api/#ffcrate-assets) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/image/)
