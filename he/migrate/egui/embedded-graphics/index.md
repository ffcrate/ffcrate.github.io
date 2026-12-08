# FFCrate

הספרייה צריכה מתאם

1,355 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/embedded-graphics/embedded-graphics)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | Vector/Canvas, חומרה אחורית |
| `Display, OriginDimensions, framebuffer` | תצוגה-line |

## הסבת התכונה

בחר את נהג התצוגה להמיר את פעולות הציור לתוך יישום Canvas.התחל עם מסך קטן עם מפתחות יציבים ולהתאים את הקלט, גודל מסגרת וזיכרון.

### פרימיטיבים, קואורדינטות וצבע

שמור את ההחלטה, גיאומטריה ותבנית bit. את הסמלים הפשוטים ביותר ניתן לבטא במונחים משותפים; לבדוק את תאימות הפלט המוצגת בתערוכה.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**בדיקת השינויים**

השווה את הקצוות של הדמות ואת אלפא על לוח היעד.

[תיעוד הדוגמה](/he/components/icon/)

### מסגרת, זיכרון והתאמה של המכשיר

לקבוע את פורמט המסגרת ואת סדר הנהג קורא.אתה תהיה ניסיון אינטראקציה של מסך טייס אחד לפני שאתה משנה את שאר UI.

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

בדוק את הגבלת הזיכרון והקלט ללא מארח חלון.

## בדקו את התוצאה

מדדו את ה- RAM, תקציב מסגרת וזמן תגובה קלט על לוח ספציפי.

## במה FFCrate תומך

לוח ומסגרת דורש את המארח שלהם.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
