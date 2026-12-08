# Spule → FFCrate

Bibliothek · Teilabdeckung

11.969 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/coil-kt/coil)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | Bild, ImageFit, Ressourcen |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache und Optionsschlüssel |

## Funktion portieren

Speichern Sie Modellschlüssel, Größenbegrenzung, Platzhalter/Fehler und Transformation. Beziehen Sie sich auf ffcrate-assets /cache zum Decodieren und Speichern, verwenden Sie das Image mit der ausgewählten Passform.

### Download- und Content-Skala

Größe und Passform des Containers angeben Das Foto ist möglicherweise erst im Backup-Bild verfügbar, der Platzhalter und der Fehlerzustand werden bestimmt.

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

Überprüfen Sie auf verschiedene Seitenverhältnisse und nicht verfügbare Ressourcen.

[Referenz zum Beispiel](/de/components/image/)

### Schlüssel und Speicher/Disk-Cache

Um dekodierte Versionen zwischenzuspeichern, sollten Sie die ungefähren Kosten in Bytes berücksichtigen.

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

Überprüfen Sie die beiden Größen einer URL und das Quetschen am Limit.

## Ergebnis prüfen

Überprüfen Sie auf Cache-Wiedererscheinen, schnelles Scrollen, Entsorgen Stornierung, EXIF und Speicher.

## Was FFCrate unterstützt

Die Decodierung hängt vom Host ab. Cache-Richtlinien, Formate und Compose-spezifische ImageLoader werden selektiv übertragen.

[FFCrate-Dokumentation](/de/api/#ffcrate-cache) · [Primärquelle](https://coil-kt.github.io/coil/)
