# תמונה: FFCrate

ארכיון תגיות: Partial Cover

7,683,290 npm) הורדת תמונות של 2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets ו- ffcrate-cache |

## הסבת התכונה

מקור דילוט, בעל מקום, תוכן, recyclingKey ו cachePolicy. Save משאבים עם מפתח הגירסה, להגביל את גודל הקידוד, להראות את בעל המקום שלך עד מוכן.

### מכיל, ממדים והתאמה

שמור את המכולה, מתאים ונקודת ההתייחסות. Placer בנוי לזמינות של המשאב המקודש.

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

Experience מכסה, מכיל ולא זמין URIs.

[תיעוד הדוגמה](/he/components/image/)

### מזומנים, prefetch and Source Change

המפתח של התמונה המופעת תלוי במשאב ובהמרות. עבור קו משוחזר, להסיר את מצב ההורדה הקודמת.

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

לגלול במהירות דרך הקלפים ולוודא שהתמונה של מישהו אחר לא מבהנת.

## בדקו את התוצאה

בדוק את החלפת המקור כאשר לגלול, טעינה חצופה / קוהור, שקיפות וסקאלה.

## במה FFCrate תומך

פורמטים BlurHash ו decoding זמינים בדרכים שונות.

[תיעוד FFCrate](/he/api/#ffcrate-assets) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/image/)
