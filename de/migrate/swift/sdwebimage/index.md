# SDWebImage → FFCrate

Bibliothek · Teilabdeckung

25.611 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/SDWebImage/SDWebImage)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `sd_setImage, placeholderImage` | Bild, ImageFit, Ressourcen |
| `SDImageCache, SDImageTransformer` | ffcrate-cache und Konvertierungsschlüssel |

## Funktion portieren

Passen Sie die URL, den Platzhalter, den Cache-Schlüssel und den Stornierungsvertrag an. Display to Image und Ressourcenbereitstellung und Caching zu ffcrate-assets und ffcrate-cache .

### Download, Platzhalter und Oberfläche

Geben Sie Größe, Fallback und Verhalten der veralteten Antwort an, wenn Sie die Zeile wiederverwenden.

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

Ändern Sie die Quelle zweimal und vergleichen Sie das endgültige Bild.

[Referenz zum Beispiel](/de/components/image/)

### Cash und Transformationen

Fügen Sie die Skalierung/Größe und die Transformations-ID in den Schlüssel ein.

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

Überprüfen Sie zwei Varianten derselben URL, wenn Sie sie herausdrücken.

## Ergebnis prüfen

Überprüfen Sie die Wiederverwendung von Zellen beim schnellen Scrollen, die Validierung der Bildgröße und aktualisieren Sie den beschädigten Cache.

## Was FFCrate unterstützt

Dekodierungsformate, progressives Bild und animierte Bilder überprüfen das Ziel-Betriebssystem.

[FFCrate-Dokumentation](/de/api/#ffcrate-cache) · [Primärquelle](https://github.com/SDWebImage/SDWebImage)
