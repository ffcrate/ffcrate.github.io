# FFCrate

צורך מתאם

17633 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/vitest-dev/vitest)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `test, expect, vi.mock` | בדיקות Cargo, תכונה ובדיקת יישום |
| `jsdom, fake timers, render` | FFCrate Testkit ו-Christ Time |

## הסבת התכונה

בדיקות התנהגות להעביר Rust בדיקות ובדיקות סצנות עם ffcrate-testkit . Save Fixture, שעון מבוקר ורצף סדר מקורי של פעולות.

### בדיקות נקיות ותלויות

לשכתב את בדיקות הכלל העסקיות ב Rust , יישם את המקור החיצוני לתכונה הברורה, שמירת הקלטים המקוריים והתשובות.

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

אותו תיקון צריך לייצר את אותן תוצאות וטעויות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### DOM, Timers ו- UI אפקטים

עבור UI, סצינות נפרדות מן הרשת.דפדפן חלקים ממשיכים לבדוק את E2E, ו Rust סצנת לרוץ עם זמן מבוקר.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**בדיקת השינויים**

השווה את השימוש, המעבר וההמתנה ללא עיכובים ידניים.

## בדקו את התוצאה

השוו את תוצאות הבדיקה בשתי הגרסאות ובדקו את התמונה באותו גודל והגדרת גופן.

## במה FFCrate תומך

צירים מזויפים ו-JS לעג APIs מוחלפים על ידי שירותי Rust מזויפים.דפדפן E2E מוסר בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-testkit) · [מקור ראשוני](https://vitest.dev/guide/)
