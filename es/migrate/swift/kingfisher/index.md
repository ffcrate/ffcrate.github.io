# Kingfisher → FFCrate

Biblioteca · Cobertura parcial

24,422 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/onevcat/Kingfisher)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | Opciones de imagen, imagen y transformación |
| `ImageCache, cacheOriginalImage` | ffcrate-cache y llave de opción |

## Porta la función

Consista con clave de caché, procesador, memoria, disco y prioridad de descarga. Coincide con ffcrate-assets , pantalla con Imagen y conversión de píxeles con ffcrate-image .

### Descarga y procesamiento

Transfiera los tamaños de los recursos y el método de procesamiento. GPU o CPU-conversión comprobar en el host seleccionado.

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

Compare el recortado de miniaturas y la sustitución de imagen.

[Referencia del ejemplo](/es/components/image/)

### llave de caché y límites

Diluir los bytes fuente y el raster procesado. El caché tiene en cuenta el presupuesto, la aplicación establece una clave de transformación única.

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

Una sola URL con dos tamaños no debe dar la misma raster.

## Comprueba el resultado

Compruebe 2×/3×DPR, EXIF, reaparición del caché y cancelación al salir del puerto de visualización.

## Qué admite FFCrate

ImageProcessor y prefetch se establecen por separado.

[Documentación de FFCrate](/es/api/#ffcrate-cache) · [Fuente primaria](https://github.com/onevcat/Kingfisher)
