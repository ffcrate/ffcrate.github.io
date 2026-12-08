# Slint Interpreter - FFCrate

יש להוסיף

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | תמונה: Scene and Causeway-Time |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## הסבת התכונה

לתפוס את היכולת להוריד קבצים .slint מותאם אישית. Compile את הממשק ב Rust ולהשתמש Fast Refresh סצנות בעת פיתוח.בתרחישים במשרה מלאה, להגביל קלטות לכפוף לschema.

### לטעון תכונות UI ונכסים מחייבים

מבנה חילוף, מחייב ושיחות מ .slint כדי להקליד Rust . דינאמית טעון שיעור מסכים בנפרד תחת החוזה.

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

משווים את נכס הקלט ואת הקריאות של הסצנה המקורית.

### עריכה מחזור העבודה

העבר את התצוגה החיה למחזור dev על אותם תיקונים.עבור תצורה של זמן ריצה, בחר מודל נתונים נתמך במקום טקסט התוכנית.

`fast_refresh.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

**בדיקת השינויים**

משנה את החתימה ובדוק אם ההון עדיין נמצא בסצנת ה-

[תיעוד הדוגמה](/he/libraries/fast-refresh/)

## בדקו את התוצאה

בדוק על כשלון של אפשרות לא ידועה, שמירה על המדינה בעת רענון, ואפשרה צורות נתונים דינמיות.

## במה FFCrate תומך

FFCrate אינו מכיל מתורגמן ברור של UI עבור קבצי משתמשים.

[תיעוד FFCrate](/he/libraries/fast-refresh/) · [מקור ראשוני](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
