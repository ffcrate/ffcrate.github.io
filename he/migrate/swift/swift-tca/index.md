# אדריכלות: FFCrate

ארכיון תגיות: Partial Cover

15,047 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/pointfreeco/swift-composable-architecture)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Reducer, StoreOf, Action` | מודל סוג והפחתה טהורה |
| `@Dependency, TestStore, Effect.cancel` | שירותים וצוותים מבוקרים |

## הסבת התכונה

צמצם התאמה, פעולה ומדינה עם העדכון המתואם.עבור חנויות מובנות, מגדיר את העברת האירועים מסצנת הילד, להפוך את ההשפעות פקודות ביטול מפורשות על ידי מזהה.

### מדינה, פעולה וצמצום

שמור את העדר של פעולות ומחק את האזורים הממלכתיים.אפקטים בהוראות היישום.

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

להפעיל רצף אחד של פעולות בשני יישום.

### תלות, חנות Test Store וביטול

להחליף את המקור החיצוני עם יישום מבחן.לאפקטים בלתי הפיכים, להגדיר את הזיהוי והשלטון כאשר deinitializing אזור הבת.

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

לבדוק את המצב לאחר ביטול ו-

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

הפעל מחדש את עקבות TestStore המקורי, ביטול על ידי זיהוי וסכסוכים של שתי תשובות.

## במה FFCrate תומך

שקיפות TCA מעליות ותצפיות מאקרו חייבות להיות תואמות לשירותים ולתמונות.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://github.com/pointfreeco/swift-composable-architecture)
