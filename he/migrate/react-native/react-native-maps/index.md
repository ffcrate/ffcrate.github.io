# FFCrate

ארכיון תגיות: Partial Cover

16017 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/react-native-maps/react-native-maps)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `MapView, Region, Marker` | מודל מצלמה, ffcrate-maps ,סמן מזהה |
| `urlTile, providers, overlay` | מקור ו- cache |

## הסבת התכונה

קואורדינטות גבוהות, סטטוס מצלמה וסמן. עבור אריחים, השתמש ffcrate-maps, ולקבל מסלולים וחתימות מהספק הנבחר שלך באמצעות API עקבי.

### לתאם, אזור וסמן

בנפרד את המיקום של המכשיר מאזור המפה. להמיר את הקואורדינטות, שמירה על קווי הרוח, קווי האורך והמרכז כללים.

`location.rs`

```rust
use ffcrate::system::{Location, LocationOptions, Reply, Request, stop_location};

fn start_tracking() -> Request {
    LocationOptions::default().watch(51, 2_000)
}

fn coordinates(reply: &Reply) -> Option<(f64, f64)> {
    let location = Location::from_reply(reply)?;
    Some((location.latitude, location.longitude))
}

fn stop_tracking() -> Request {
    stop_location(52)
}
```

**בדיקת השינויים**

בודק בנפרד את הגיאוגרפיה האסורה ואין רשת במיקום ידוע כבר.

### Tails, cache and ספק

ציין את המפתח (מספק, z, x, y) ואת התקציב.אם התרחיש הראשוני תלוי באשכול, מסלול או וקטורים, לשמור אותו בצד ISP לנמל.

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

לעומת גודל, תגמול והתנהגות ב antimeridian.

## בדקו את התוצאה

בדוק את המיפוי בגבול של געגועים, צ'ינג של אריחים, מחוות, רזולוציה גיאוגרפיה וסמכות של המפה.

## במה FFCrate תומך

יש קצת מפה. Native MapKit / Google Maps אובייקטים, סגנונות וקטור, routing ומקבץ נבדק נבדקים בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-maps) · [מקור ראשוני](https://github.com/react-native-maps/react-native-maps)
