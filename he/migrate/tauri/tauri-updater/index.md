# FFCrate

ארכיון תגיות: Partial Cover

1,521,216 הורדות של npm) @tauri-apps/plugin-updater עבור 2026-11-26 - 2026-12-02. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota , מראות וחבילת חתום |
| `check, downloadAndInstall` | הכנה, התקנה ושיקום |

## הסבת התכונה

העברת המפתח הציבורי, ערוצי שחרור, מדיניות גרסאות, וזמינות מראה לאינדקס FFCrate חתום, השתמש בשרשרת מכושפת ראשונה נפרדת מטורי לחבילה חדשה.

### Metadata, כתובת URL ואימות

ליצור אינדקס חדש ומפתח עבור הערוץ שנבחר, שם הגרסה והפלטפורמה חייבים להתאים את החפץ הזמין.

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

בדוק את הבחירה בין שתי מראות וחתימה רעה.

[תיעוד הדוגמה](/he/libraries/ota/)

### התקנה, התקדמות ונפילה

קביעת מדיניות רולבק ו-schema מעברים בנפרד מטעינה החבילה, הצג שגיאה אם אתה לא יכול ליישם את הגרסה החדשה.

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

לעצור באמצע ההורדה ולבדוק לפתוח את הגרסה הישנה.

## בדקו את התוצאה

בצע שדרוג רגיל, כישלונות הרשמה, שגיאות רשת, וגלגל כאשר הוא מחדש.

## במה FFCrate תומך

מנפסטים ותוכניות חתימה הם שונים.עדכון לינוקס דורש מארח קיים.

[תיעוד FFCrate](/he/libraries/ota/) · [מקור ראשוני](https://v2.tauri.app/plugin/updater/)
