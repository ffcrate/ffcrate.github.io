# SDWebImage → FFCrate

Library · Partial coverage

25,611 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/SDWebImage/SDWebImage)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `sd_setImage, placeholderImage` | Image, ImageFit, resources |
| `SDImageCache, SDImageTransformer` | ffcrate-cache and conversion key |

## Port the feature

Match the URL, the placeholder, the cache key and the cancellation contract. Display to Image, and resource delivery and caching to ffcrate-assets and ffcrate-cache.

### Download, placeholder and surface

Specify the size, fallback, and behavior of the outdated response when you reuse the line.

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

Quickly change the source twice and compare the final picture.

[Example reference](/components/image/)

### Cash and transformations

Include scale/resize and transformation ID in the key. Set your memory cache budget to a decoded size.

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

Check two variants of the same URL when you push it out.

## Verify the result

Check cell reuse when scrolling fast, image size validation, and update the damaged cache.

## What FFCrate supports

Decoding formats, progressive image and animated images check on the target OS.

[FFCrate documentation](/api/#ffcrate-cache) · [Primary source](https://github.com/SDWebImage/SDWebImage)
