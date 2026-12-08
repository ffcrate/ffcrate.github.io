# FFCrate

ארכיון תגיות: Partial Cover

7,437 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/rrousselGit/riverpod)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | שירותים, use_service, מנוי |
| `FutureProvider.family, AsyncValue, autoDispose` | המונחים: key ID and Cancel |

## הסבת התכונה

הזיז ספקים כדי להקליד שירותים ו repositories. AsyncValue לחסוך כמו מדינות enum, משפחה כמו מפה על ידי פרמטרים, autoDis נניח כבעלים סוגרים את המשימה בניקוי.

### ספק, סקופ ו-Override

להעביר את בתי החרושת לשירות לאזורים שורש ונוכרים.קרא/שעון להבחין על ידי הצורך לעדכן את הנוף.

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

להחליף API באזור אחד ולבחון את מצב השכנות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### AsyncValue, משפחות ורכבות

טעינה מהירה / נתונים / טרור כמדינות נפרדות.הפרמטר המשתנה יוצר מפתח שאילתה חדש; להגדיר ניקוי כאשר לא חשוב.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**בדיקת השינויים**

לעזוב את העתיד ולהיכנס למקרים אחרים עם הגדרה חדשה.

## בדקו את התוצאה

בדוק את Override במבחן, ביטול טיפול, תמונות של שתי הגדרות וספק עדכון על החזרה.

## במה FFCrate תומך

גרף הספק ונהרפוד דור משותף אינם בנויים באופן אוטומטי.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://riverpod.dev/docs/introduction/getting_started)
