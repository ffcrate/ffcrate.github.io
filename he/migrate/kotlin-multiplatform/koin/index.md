# FFCrate

ניתן להעביר ספרייה

10,032 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/InsertKoinIO/koin)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `module, single, factory` | שירותים, תכונות ובעלי תוחלת חיים |
| `main scope, scoped, test module` | לספק_services ו-Colletures |

## הסבת התכונה

השוואת יחיד / מספק / Services::scope עבור Override ואת המעצבים שלך למפעלים.פעם, להגדיר את תהליך הרכב ואת תלות במבחן.

### מודולים ותלויים

התאמת הממשק בקוטלין עם Rust תכונה. עבור מפעל, ליצור במפורש אובייקט כאשר אתה בונה את ההיקף הרצוי.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

להחליף את המתאם באזור הבדיקה ולחזור למקור.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### הופעות ומבחן

האזור של המסך באמצעות לספק_services מכיל רק שינויים מקומיים, שאר העוגנים הם תורשתיים.

**בדיקת השינויים**

בדוק כי לאחר שעזב את האזור, השירות המקורי חוזר.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק מקרה אחר עבור שני חלונות, רכוב בעץ הבת ואין בלוק מחזורי בהתחלות.

## במה FFCrate תומך

סריקת רכב ומכלי מחזור חיים Koin אינם ניידים.

[תיעוד FFCrate](/he/guides/architecture/) · [מקור ראשוני](https://insert-koin.io/docs/reference/introduction/)
