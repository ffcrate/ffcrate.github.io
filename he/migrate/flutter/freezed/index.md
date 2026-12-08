# FFCrate

הספרייה צריכה מתאם

2,198 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/rrousselGit/freezed)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO ו- Versionized |

## הסבת התכונה

השוואת גרסאות איחוד עם Rust enum, אובייקטים בעלי ערך עם הוראה. Define Clone / PartialEq ואת תוכנית הסידור בנפרד מ UI.

### רשומות, איגודים ועתקים עם

שגיאות או אפשרויות פעולה enum, שדות שוויון - Rust מפורש -טיפים. העתק עם החלפת הרשומה המבנית הרצויה.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**בדיקת השינויים**

בדוק את כל הענפים של הישן כאשר / מפה על תיקונים.

### המונחים ו- compatibility

שמור שמות חוט, ערכי enum ושדות ללא תשלום היסטוריים להיכנס לגרסת היצוא כאשר אתה משנה את התוכנית.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**בדיקת השינויים**

לפענח את המטען הישן, את האפשרות הלא מוכרת ואת הערך החסר.

## בדקו את התוצאה

בדוק את הסבב של JSON קיים, תג לא ידוע, אפסיות, וגרסאות התאמות מבחנים.

## במה FFCrate תומך

הגנרטור דארט וועידת ג'ייסון שלה לא רצים בתוך קרגו.

[תיעוד FFCrate](/he/guides/project-structure/) · [מקור ראשוני](https://pub.dev/packages/freezed)
