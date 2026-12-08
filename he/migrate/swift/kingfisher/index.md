# FFCrate

ארכיון תגיות: Partial Cover

24422 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/onevcat/Kingfisher)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | צילום: ImageFit and Change Options |
| `ImageCache, cacheOriginalImage` | ffcrate-cache ומפתח אפשרויות |

## הסבת התכונה

Consist עם מפתח cache, מעבד, זיכרון, דיסק והורדת עדיפות. Match להורדה עם ffcrate-assets , להציג עם Image, ו pixel המרה עם ffcrate-image.

### הורדה ועיבוד

הגדלת משאבים ושיטת עיבוד. GPU או CPU-conversion לבדוק את המארח הנבחר.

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

השווה את האגודל ואת התמונה החלפת.

[תיעוד הדוגמה](/he/components/image/)

### מפתח Cache וגבולות

דילול את המקור עטורות ואת ה-raster המעובד.ה-Cache לוקח בחשבון את התקציב, היישום קובע מפתח טרנספורמציה ייחודי.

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

כתובת URL אחת עם שני גדלים לא צריך לתת את אותו raster.

## בדקו את התוצאה

בדוק 2×3xDPR, EXIF, להופיע מחדש מן המטמון והביטול בעת היציאה מ- Viewport.

## במה FFCrate תומך

ImageProcessor ו prefetch נקבעים בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-cache) · [מקור ראשוני](https://github.com/onevcat/Kingfisher)
