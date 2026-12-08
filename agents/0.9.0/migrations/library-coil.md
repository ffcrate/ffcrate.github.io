# Coil → FFCrate

Library · Partial coverage

11,969 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/coil-kt/coil)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | Image, ImageFit, resources |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache and option key |

## Port the feature

Save model keys, sizing limitation, placeholder/error and transform. Refer to ffcrate-assets/cache for decoding and storage, use the Image with the fit selected.

### Download and content scale

Specify the size and fit of the container. The photo may not be available until the backup picture, determine the placeholder and the error state.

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

Check for different aspect ratios and unavailable resources.

[Example reference](/components/image/)

### Keys and memory/disk cache

Include URL, size, and transformation in the key. To caching decoded versions, consider the approximate cost in bytes.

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

Check the two sizes of one URL and the squeezing at the limit.

## Verify the result

Check for cache reappearance, fast scrolling, dispose cancellation, EXIF and memory.

## What FFCrate supports

Decoding depends on the host. Cache policies, formats and Compose-specific ImageLoader transfer selectively.

[FFCrate documentation](/api/#ffcrate-cache) · [Primary source](https://coil-kt.github.io/coil/)
