# Kingfisher → FFCrate

Library · Partial coverage

24,422 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/onevcat/Kingfisher)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | Image, ImageFit and transform options |
| `ImageCache, cacheOriginalImage` | ffcrate-cache and option key |

## Port the feature

Consist with cache key, processor, memory, disk, and download priority. Match download with ffcrate-assets, display with Image, and pixel conversion with ffcrate-image.

### Downloading and processing

Transfer resource sizes and processing method. GPU or CPU-conversion check on the selected host.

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

**Check your changes**

Compare the thumbnail trimming and the image substitution.

[Example reference](/components/image/)

### Cache key and limits

Dilute the source bytes and the processed raster. The cache takes into account the budget, the application sets a unique transformation key.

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

**Check your changes**

A single URL with two sizes should not give the same raster.

## Verify the result

Check 2×/3×DPR, EXIF, reappearance from the cache and cancellation when exiting viewport.

## What FFCrate supports

ImageProcessor and prefetch are set up separately.

[FFCrate documentation](/api/#ffcrate-cache) · [Primary source](https://github.com/onevcat/Kingfisher)
