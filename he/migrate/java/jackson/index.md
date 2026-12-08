# ג'קסון FFCrate

הספרייה צריכה מתאם

2,378 GitHub) ג'קסון כוכבי Core ב-2026-12-04. [מקור אינדיקטור](https://github.com/FasterXML/jackson-core)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust struct/enum ו-codec |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | בודק |

## הסבת התכונה

הסירו את הכללים לסידור אובייקטים של Java ואת השם של כל שדה פרוטוקול. Secure את הייצוג החיצוני של DTO עם בדיקות חוזה ולהעביר רק את הקידודים הנדרשים על ידי התסריט.

### DTO, שדות ופולימורפיזם

שמור שמות חוט וערכים discriminator בעת העברת מודלים.הצורה שנוצרת של פעולות להוביל הענפים המפורשים.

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

בורח כל סוג היסטורי של אובייקט.

### Defaults and Version תאימות

לקבוע מה לעשות עם שדות לא ידועים, נעדרים ואפסיים, לחתום על גרסה למעגל כאשר המשמעות של הגוף משתנה.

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

קורא את הסיפורה הישנה ואת הגרסה הבלתי נתמכות.

## בדקו את התוצאה

השווה את אותם JSONs עבור תאריכים, אפסים, שדות לא ידועים, enum ואוספים מזוינים.

## במה FFCrate תומך

השרת ג'קסון יכול להישאר מאחורי API הקודם עבור Rust, בחר במפורש את גישת הסידוריות ואת מקומו בגרף הבנייה.

[תיעוד FFCrate](/he/guides/project-structure/) · [מקור ראשוני](https://github.com/FasterXML/jackson-core)
