# Kingfisher → FFCrate

Bibliothek · Teilabdeckung

24.422 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/onevcat/Kingfisher)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | Image, ImageFit und Transformationsoptionen |
| `ImageCache, cacheOriginalImage` | ffcrate-cache und Optionsschlüssel |

## Funktion portieren

Bestehen Sie aus Cache-Schlüssel, Prozessor, Speicher, Festplatte und Download-Priorität. Abgleichen Sie den Download mit ffcrate-assets, Anzeige mit Image und Pixelkonvertierung mit ffcrate-image.

### Download und Verarbeitung

Ressourcengrößen und Verarbeitungsmethode übertragen. GPU- oder CPU-Konversionsprüfung auf dem ausgewählten Host.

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

**Änderungen überprüfen**

Vergleichen Sie die Miniaturansicht und die Bildsubstitution.

[Referenz zum Beispiel](/de/components/image/)

### Cache Key und Limits

Verdünnen Sie die Quellbytes und das verarbeitete Raster. Der Cache berücksichtigt das Budget, die Anwendung legt einen eindeutigen Transformationsschlüssel fest.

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

**Änderungen überprüfen**

Eine einzelne URL mit zwei Größen sollte nicht das gleiche Raster geben.

## Ergebnis prüfen

Überprüfen Sie 2×/3×DPR, EXIF, Wiedererscheinen aus dem Cache und Stornierung beim Beenden des Viewports.

## Was FFCrate unterstützt

ImageProcessor und Prefetch werden separat eingerichtet.

[FFCrate-Dokumentation](/de/api/#ffcrate-cache) · [Primärquelle](https://github.com/onevcat/Kingfisher)
