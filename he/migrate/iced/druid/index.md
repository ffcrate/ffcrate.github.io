# FFCrate

המונחים: need a adapter

9695 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/linebender/druid)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Data, Lens, WidgetPod` | סצנות, סקופ וקלטות מפורשות |
| `PaintCtx, Env, LifeCycle` | גרפיקה, צבע ואפקט |

## הסבת התכונה

אם פרויקט השתמש היסטורית ב- Druid, בחר נתונים / Lens ו-Widget Lifecycle. Match עדשה לכתובת המודל ו- Piet Painter to Canvas.

### נתונים, Lens ו-WidgetPod

להעביר את הקרנה לנס כפונקציה קריאה ופעולת כתיבה. לקבוע את מזהה תת-קרקעי ללא קשר לערך.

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

כאשר שדה אחד עודכן, הלוח השני שומר על המדינה שלו.

### ארכיון תגיות: Env and the Life Cycle

לתרגם את הנושא לתפקידים, למשוך פעולות לתוך נוד ומשאבים וקטור ככל האפשר, לירות את מחזור החיים הרצוי בתוקף מתאם.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**בדיקת השינויים**

השווה את הנושא, ציור ושחרור משאבים.

[תיעוד הדוגמה](/he/libraries/theme/)

## בדקו את התוצאה

בדוק את השינוי במבנה מקונן, להתמקד, קליפים ו- IMEs.

## במה FFCrate תומך

ד"ר ומומחיות Piet backends אינם נכללים בזמן הריצה.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://github.com/linebender/druid)
