# FFCrate

ארכיון תגיות: Partial Cover

2,174 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/Baseflow/flutter-permission-handler)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | תוצאות ויכולות |
| `openAppSettings, manifest keys` | בניית פרופילים ו- Host Status Update |

## הסבת התכונה

השווה סוגים של הרשאות עם תמונות ובקשות באמצעות חבילת מערכת FFCrate.שים את הטקסטים ההצדקה וההצהרה בהגדרות של כל יישום.

### סטטוס, אימות וחקירה

ניתוק בין החלטה, זמינות תפעול והצורך בפעולה בהגדרות מערכת ההפעלה.מעמד המארח תואם לממשק.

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

Simulate הכחיש, לא זמין, בקשות חוזרות.

### Manifesto וחזר מהגדרות

בדוק את הצהרות החובה ולקרוא מחדש את הסטטוס כאשר אתה חוזר, להסיר את ההתבוננות בעת למחוק את המסך.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**בדיקת השינויים**

משנה את ההחלטה בהגדרות וחוזרים לצורה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את הבקשה הראשונה, אל-לא, גישה מוגבלת וכניסה מחדש לאחר שינוי הרשאות בהגדרות.

## במה FFCrate תומך

זכויות תלויות בגרסת המארח וה-OS. בדוק את המערכת מגלה שאתה צריך.

[תיעוד FFCrate](/he/api/#ffcrate-system) · [מקור ראשוני](https://pub.dev/packages/permission_handler)
