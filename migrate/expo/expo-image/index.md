# Expo Image → FFCrate

Library · Partial coverage

7,683,290 npm · expo-image downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets and ffcrate-cache |

## Port the feature

Dilute source, placeholder, contentFit, recyclingKey and cachePolicy. Save resources with the version key, limit the decoding size, show your placeholder until ready.

### Container, dimensions and fit

Save the container, fit and reference point. Placeholder is built to the availability of the decoded resource.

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

Experience cover, contain, and unavailable URIs.

[Example reference](/components/image/)

### Cash, prefetch and source change

The key of the decoded image depends on the resource and the conversion. For a reused line, remove the state of the previous download.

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

Quickly scroll through the cards and make sure that someone else’s photo does not flash.

## Verify the result

Check source replacement when scrolling, cached/offline loading, transparency and scaling.

## What FFCrate supports

BlurHash and decoding formats are available in different ways.

[FFCrate documentation](/api/#ffcrate-assets) · [Primary source](https://docs.expo.dev/versions/latest/sdk/image/)
