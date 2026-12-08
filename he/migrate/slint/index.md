# FFCrate

העבירו מאפיינים, קריאות חוזרות ומודל רשימה של רכיב Slint לסצנת Rust.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `export component, in property, callback` | Rust - ארגומנטים, פעולה |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | Canvas מארח, מתאם חומרה |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### מניות, נכסים ו-Callbacks

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### מיכלים ורעננים

הזיזו את התכשיט, ⁇ , גודל מינימלי ומתח, ולאחר מכן למדוד את הרשת בהחלטות המקוריות.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**בדיקת השינויים**

לבדוק את רוחב התאים ברוחב קטן ולהגדיל את גודל הגופן.

[תיעוד הדוגמה](/he/libraries/layout/)

### Binding, מודל ו חזרות

להסיר חישובים נסתרים מנכס מחייב, לחשב מקלטים מפורשים.עבור מערך, לקחת מפתח יציב מהערך.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**בדיקת השינויים**

Modify רכיב של המודל הקיים, לבדוק את המסנן ואת המיקום.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### חלון ומשלוח אירועים

לחתום על אירועים לחלון ספציפי ולשמור על סדר עדכונים.כאשר מוטבע במחזור קיים, לזהות את הבעלים של פקודות.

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

לחץ על הכפתור משתי חלונות ובדוק היכן המדינה משתנה.

### נבנה-in מארח ו prototyping

ראשית, לאשר את המארח זמין, קלט ותצוגה. עבור בקר לא סטנדרטי, לנעול את הפרוטוקול ולהשאיר את החומרה על הצד הישן עד לבדוק את המתאם.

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

מודד את הזיכרון ואת קצב המסגרת על הלוח ולבדוק את אובדן המגע.

24812 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/slint-ui/slint)

## השוואה ל־FFCrate

### תיאור המסך

#### `Slint`

סליינט מתאר תכונות, שיחות ועץ חזותי ב- .slint, המקשר אותם עם Rust או C++ קוד.

[תיעוד הפרויקט](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

FFCrate מתאר את העץ באמצעות Rust ונוף! עם Rust - אימות טיפוס. widget משתמש ניתן לכתוב באותה קובץ כמו מטפל המדינה שלו.

[תיעוד FFCrate](/he/libraries/macros/)

### תוצרת Native ודפדפן

#### `Slint`

Slint מאפשר לך לבחור ממשקי פלט שונים, כולל אלה תחת מוטבע.

[תיעוד הפרויקט](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

Native FFCrate מארחים לקרוא עץ Canvas משותף, ואת מארח האינטרנט פרויקטים סמנטיים לתוך DOM ויצוא דפי מאותו הקוד.

[תיעוד FFCrate](/he/libraries/web/)

## תעדו את ההתנהגות המקורית

להרכיב את המרכיב מנכסים ציבוריים, שיחות, StandardListView ו-state/transition. Remove את גודל החלון המינימלי ואת הפלטפורמה בונה.

## הסבת התצוגה

איסוף View/Node ו- widgets, העברת רכוש המחייב ערך רב, קריאה לפעולה. Declare מעבר או תנועה בנפרד ולשמור את המפתחות לרשימות דינמיות.

## נתונים ומארח

צור קשר את התחום המשותף Rust ישירות, להחליף את החלון ואת לולאת האירוע. עבור המיקרובקר, להכין את ה- Canvas ואת מתאם קלט עבור לוח ספציפי.

## השוו בין שתי הגרסאות

השווה 1x/2 × סולם, סדר מיקוד ודלפק שלב הפריסה נגד עבור MCUs, דורש מדידת RAM, גודל בינארי ומחזור רענון על הלוח.

[תיעוד הפרויקט](https://docs.slint.dev/latest/docs/slint/)

## ספריות וכלים

- [embedded-graphics](/he/migrate/slint/embedded-graphics/index.md)
- [Embedded Slint / גרפיקה מוטבעת](/he/migrate/slint/embedded/index.md)
- [עקבו אחרי Slint Interpreterter](/he/migrate/slint/slint-interpreter/index.md)
- [מודל / ModelRc](/he/migrate/slint/slint-model/index.md)
- [לינוקס שולחן העבודה](/he/migrate/slint/wayland/index.md)
