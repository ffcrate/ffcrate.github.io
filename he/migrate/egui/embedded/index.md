# Embedded Slint / Embedded גרפיקה FFCrate

APIs וסטנדרטים - צריכים להוסיף

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `no_std, Display, Platform` | ארכיון תגיות: Canvas Host and Input Protocol |
| `DrawTarget, dirty region` | Canvas, Limitation of Structure Area |

## הסבת התכונה

תצוגה נבחרת, RAM, קלט וקצב מסגרת. Leave the Rust במאי ללא סטד איפה הוא תומך בו, להגדיר את Canvas שלך צינורות מסגרת, ולאחר מכן להעביר מסך קטן אחד.

### Input, תצוגה וזיכרון

לנעול את התצוגה ABI, סוגי קלט ותקציב הזיכרון.בחר מסך אחד לפני שכל היישום נודד.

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

מדד זיכרון וקלט לב במכשיר מסוים.

### פלט Pixel ועדכונים חלקיים

לתאם התאמה, גדלים ועדכונים אזורים.אם אין לך החזר, שמור את פלט הכרטיס עבור המתאם.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**בדיקת השינויים**

לבדוק את פינות המסך ולעבוד עם buffer מינימלי.

## בדקו את התוצאה

לאסוף לוח מטרה, למדוד RAM / flash, לבה מגע ומשיכה מחדש ללא האצה חומרה.

## במה FFCrate תומך

אין BSP מוכן, HAL עבור לוחות, לוח הזמנים והצגת נהגים ב FFCrate.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
