# FFCrate

SDK צריך מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | Embedded, Viewport, הודעות |

## הסבת התכונה

בחר מסך תחת אחד UIViewController. Save Parentניווט, מנהל מקלדת וזכויות. FFCrate משטח להתחבר באמצעות יישום Embedded ו Canvas, הצירים להקצות אירועים.

### UIViewController and list

להסיר את האחריות של הבקר עבור נתונים וקלט.הזיז את השולחן על ידי מגזרים יציבים וגובה שורות.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**בדיקת השינויים**

פתח את הרשימה עם גבהים מעורבים, לשנות את הסוג הדינמי.

[תיעוד הדוגמה](/he/components/flash-list/)

### Delegate, Delegate and Safe Area

שמור את UIKit כמו ההורה של הסצנה.עבור את האזור הבטוח ואת הממדים פעם, ואת back-ups באמצעות פרוטוקול ידוע.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

בדוק את התור, המקלדת והסגירה של המכשיר.

## בדקו את התוצאה

השוואת מחזור חיים עם דחייה, גיליון, סיבוב והחלפת משימה, VoiceOver ו- Native מחוות.

## במה FFCrate תומך

אין מנעול אוטומטי מתוצרת UIViewController עבור כל פרויקט. UIKit API אינטגרציה נשמרת על ידי מתאם היישום.

[תיעוד FFCrate](/he/api/#ffcrate-brownfield) · [מקור ראשוני](https://developer.apple.com/documentation/uikit)
