# SDWebImage → FFCrate

Biblioteca · Cobertura parcial

25,611 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/SDWebImage/SDWebImage)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `sd_setImage, placeholderImage` | Imagen, ImageFit, recursos |
| `SDImageCache, SDImageTransformer` | ffcrate-cache y clave de conversión |

## Porta la función

Coincide con la URL, el marcador de posición, la clave de caché y el contrato de cancelación. Visualización a la imagen, y entrega de recursos y caché a ffcrate-assets y ffcrate-cache.

### Descarga, marcadores de posición y superficie

Especifique el tamaño, el retroceso y el comportamiento de la respuesta obsoleta cuando reutiliza la línea.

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

Cambiar rápidamente la fuente dos veces y comparar la imagen final.

[Referencia del ejemplo](/es/components/image/)

### Efectivo y transformaciones

Incluya el ID de escala / tamaño y transformación en la clave. Establezca su presupuesto de caché de memoria a un tamaño decodificado.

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

Compruebe dos variantes de la misma URL cuando la empuja hacia fuera.

## Comprueba el resultado

Revise la reutilización de la célula al desplazarse rápido, validación del tamaño de la imagen, y actualice la caché dañada.

## Qué admite FFCrate

Formatos de decodificación, imagen progresiva e imágenes animadas verifican el sistema operativo objetivo.

[Documentación de FFCrate](/es/api/#ffcrate-cache) · [Fuente primaria](https://github.com/SDWebImage/SDWebImage)
