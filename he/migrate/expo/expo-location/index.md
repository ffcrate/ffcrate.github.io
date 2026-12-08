# FFCrate

ארכיון תגיות: Partial Cover

4,307,222 npm) הורדת המעבר ל-2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | אפשרויות וזכויות מארחות |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## הסבת התכונה

בנפרד GetCurrentPosition, שעון פנים, הרשאות, מיקום רקע וגיאוקרטיה. השתמש ffcrate-system לצילום תצפית והתבוננות, להשאיר את השאר לתאים הילידים.

### הרשאות וממד אחד

הרשיון ציין לפני שקראו לאתר. לנתק את סירוב המשתמש משירות לא זמין.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**בדיקת השינויים**

לבדוק את המיקום הגיאוגרפי המדויק והמוגבל.

### התבוננות ורקע

לקשור את השעון אל זמן המסך.Background תוכנית מפורשת דרך המנגנון הילידים הנתמך והחלטותיו.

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

התרחק מהמסך ולוודא כי השעון הקדמי הושלם.

## בדקו את התוצאה

אישור Revoke, לבדוק קואורדינטות משוערות ודיוק, לשחזר לאחר התחלה קרה ולעצור מנויים.

## במה FFCrate תומך

רקע גיאוגרפיה, גיאוגרפיה וגיאוקרטיה דורשים מודול נפרד.

[תיעוד FFCrate](/he/api/#ffcrate-system) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/location/)
