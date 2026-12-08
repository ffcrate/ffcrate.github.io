# Coil → FFCrate

Biblioteca · Cobertura parcial

11,969 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/coil-kt/coil)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | Imagen, ImageFit, recursos |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache y llave de opción |

## Porta la función

Guardar llaves modelo, limitación de tamaño, marcador de posición/error y transformación. Consulte ffcrate-assets /cache para decodificación y almacenamiento, utilice la imagen con el ajuste seleccionado.

### Descarga y escala de contenidos

Especifique el tamaño y el ajuste del contenedor. La foto puede no estar disponible hasta la imagen de respaldo, determinar el marcador de lugar y el estado de error.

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

Comprobar diferentes ratios de aspecto y recursos no disponibles.

[Referencia del ejemplo](/es/components/image/)

### Llaves y caché de memoria/disk

Incluya URL, tamaño y transformación en la clave. Para caché versiones decodificadas, considere el coste aproximado en bytes.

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

Compruebe los dos tamaños de una URL y el apretado en el límite.

## Comprueba el resultado

Compruebe la reaparición de caché, desplazamiento rápido, cancelación de eliminación, EXIF y memoria.

## Qué admite FFCrate

Decodificación depende del host. Políticas, formatos y transferencia de ImageLoader específica para cada caso.

[Documentación de FFCrate](/es/api/#ffcrate-cache) · [Fuente primaria](https://coil-kt.github.io/coil/)
