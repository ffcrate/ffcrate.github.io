# FFCrate

ארכיון תגיות: Partial Cover

1169 כוכבי GitHub ב-2026-12-4. [מקור אינדיקטור](https://github.com/coil-kt/coil)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | צילום: ImageFit, Resources |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache ומפתח אפשרויות |

## הסבת התכונה

שמור על מפתחות מודל, sizing מגבלה, בעל מקום / טרור ושינוי.פר ל ffcrate-assets /cache עבור decoding ו אחסון, להשתמש בתמונה עם ההתאמה שנבחרה.

### הורד והיקף התוכן

ציין את הגודל והתאים של מיכל.התמונה לא יכולה להיות זמינה עד תמונת הגיבוי, לקבוע את בעל המקום ואת מצב השגיאה.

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

**בדיקת השינויים**

בדוק עבור יחסי היבט שונים ומשאבים לא זמינים.

[תיעוד הדוגמה](/he/components/image/)

### מפתחות וזיכרון / Disk cache

כולל כתובת URL, גודל, וטרנספורמציה במפתח.כדי לחדד גרסאות מקובעות, לשקול את העלות המשוערת של עוויתות.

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

**בדיקת השינויים**

לבדוק את שני הגדלים של כתובת URL אחת ואת הצפה במגבלה.

## בדקו את התוצאה

בדוק עבור cache להופיע, לגלול מהיר, להיפטר ביטול, EXIF וזיכרון.

## במה FFCrate תומך

ירידה תלויה במדיניות המארחת של Cache, פורמטים ו- Compose-specific ImageLoader להעביר באופן סלקטיבי.

[תיעוד FFCrate](/he/api/#ffcrate-cache) · [מקור ראשוני](https://coil-kt.github.io/coil/)
