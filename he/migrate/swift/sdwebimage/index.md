# FFCrate

ארכיון תגיות: Partial Cover

25611 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/SDWebImage/SDWebImage)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `sd_setImage, placeholderImage` | צילום: ImageFit, Resources |
| `SDImageCache, SDImageTransformer` | ffcrate-cache ומפתח המרה |

## הסבת התכונה

התאמת כתובת ה-URL, בעל המקום, מפתח המטמון וחוזה הביטול.הצגת תמונה, ומשלוח משאבים ו- ffcrate-assets ו-ffcrate-cache.

### הורד, בעל מקום ומשטח

ציין את הגודל, הנפילה וההתנהגות של התגובה המיושנת בעת שימוש חוזר בקו.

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

לשנות במהירות את המקור פעמיים ולהשוות את התמונה הסופית.

[תיעוד הדוגמה](/he/components/image/)

### מזומנים וטרנספורמציות

כולל סולם / גודל וזיהוי טרנספורמציה במפתח.קבע את התקציב של כאב הזיכרון שלך לגודל קודר.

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

בדוק שתי גרסאות של אותו כתובת URL כאשר אתה דוחף אותו.

## בדקו את התוצאה

בדוק שובו של התא בעת לגלול מהר, אימות גודל התמונה, ועדכון את השבר הפגום.

## במה FFCrate תומך

פורמטים של ירידה, תמונה מתקדמת ותמונות אנימציה לבדוק על המטרה OS.

[תיעוד FFCrate](/he/api/#ffcrate-cache) · [מקור ראשוני](https://github.com/SDWebImage/SDWebImage)
