# FFCrate

הספרייה צריכה מתאם

17689 GitHub) כוכבי Dgger ב 2026-12-04. [מקור אינדיקטור](https://github.com/google/dagger)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Module, @Binds, @Qualifier` | שירותים, Rust תכונה או סוג חדש |
| `@AndroidEntryPoint, @TestInstallIn` | בנייה מארחת ומספקת_services |

## הסבת התכונה

תרגם מודול /bindings, היקפו סינגלים ו qualifiers לתוך מבנים ושירותים מטיפוס. Android פעילות / חנויות גשר פלטפורמה תלויות.

### קידודים, מישורים ומבודדים

צמצום המחייב Rust - סוג, ו לחלק מקרים מעורפלים עם סוגים חדשים. ציין את האזור של היישום או המסך.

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

עבודה ובדיקת מקרים מותרים בתחומם.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### התאמות ותחליפי מבחן

המארח יוצר את האזור השורשי.המסך מקבל רק את הנמלים הרצויים, המבחן מחליף נמל אחד דרך היקף הבת.

**בדיקת השינויים**

להפעיל את הסצנה עם שירות בלתי נגיש ותיקון.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את מבחן Override, חסר שגיאות שירות, טווח חלון מרובים, ופעילות לשחזר.

## במה FFCrate תומך

הסטיות והגרף הדאגר אינן מוכללות באופן אוטומטי עבור Rust .

[תיעוד FFCrate](/he/guides/architecture/) · [מקור ראשוני](https://dagger.dev/hilt/)
