# Expo Bild: FFCrate

Bibliothek · Teilabdeckung

7.683.290 npm · Expo-Bild-Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets und ffcrate-cache |

## Funktion portieren

Quelle, Platzhalter, ContentFit, RecyclingKey und CachePolicy verdünnen. Ressourcen mit dem Versionsschlüssel speichern, die Dekodierungsgröße begrenzen, den Platzhalter bis fertig zeigen.

### Behälter, Abmessungen und Passform

Speichern Sie den Container, die Passung und den Referenzpunkt. Der Platzhalter ist auf die Verfügbarkeit der dekodierten Ressource ausgelegt.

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

Erleben Sie Cover, Enthalten und nicht verfügbare URIs.

[Referenz zum Beispiel](/de/components/image/)

### Cash, Prefetch und Source Change

Der Schlüssel des decodierten Bildes hängt von der Ressource und der Konvertierung ab.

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

Scrollen Sie schnell durch die Karten und stellen Sie sicher, dass das Foto eines anderen nicht blinkt.

## Ergebnis prüfen

Überprüfen Sie den Quellenaustausch beim Scrollen, Cached / Offline-Laden, Transparenz und Skalierung.

## Was FFCrate unterstützt

BlurHash- und Decodierungsformate sind auf unterschiedliche Weise verfügbar.

[FFCrate-Dokumentation](/de/api/#ffcrate-assets) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/image/)
