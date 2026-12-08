# FFCrate

ארכיון תגיות: Partial Cover

7,826,952 npm) Expo-updates להורדה עבור 2026-11 - 2026-1202-02. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `updates.url, runtimeVersion, channel` | חבילה סגורה, אינדקס והתאמה |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | תגית: Check and Delivery Channel |

## הסבת התכונה

פרסמו ל־macOS ול־Windows את חבילת המחשב החתומה ואת אינדקס הגרסאות. לבניות מובייל מקומיות השתמשו בערוץ ההפצה הנתמך.

### ערוצים, גרסאות ואינדקס

עבור כל מארח, להגדיר גרסה של החבילה וראיה.לשמור בנפרד את חוזה הנתונים העובר עדכון.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**בדיקת השינויים**

שולח מראה לא זמין וחתימה של מישהו אחר.

[תיעוד הדוגמה](/he/libraries/ota/)

### פרסום, התקנה וריצה

בנפרד את החבילה שולחן העבודה ואת השחרור הנייד. הכינו גרסה, חפצים, לשחזר ולבדוק את המעגל על רולבק.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**בדיקת השינויים**

החזרה להודעה הקודמת חייבת לפתוח את הנתונים שנוצרו קודם לכן.

## בדקו את התוצאה

התקינו גרסה קודמת. נתקו מראה, בדקו שחתימה שגויה נדחית, וודאו שכשל התקנה משאיר את האפליקציה הישנה ואת הנתונים זמינים.

## במה FFCrate תומך

‏EAS Update בוחר עדכון שתואם לגרסת סביבת הריצה. OTA במחשב של FFCrate מתקין חבילה חתומה. הגדירו מדיניות הפצה לפי גרסאות החבילות.

[תיעוד FFCrate](/he/libraries/ota/) · [מקור ראשוני](https://docs.expo.dev/eas-update/introduction/)
