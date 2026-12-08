# FFCrate

APIs וסטנדרטים - צריכים להוסיף

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | מתאם מארח משלך, Windows / macOS מארח |
| `wl_seat, text-input, pointer` | הגבול בין אירועים ל- WindowCommand |

## הסבת התכונה

אם אתה צריך לינוקס Native.בזמן שאתה לחסוך את המארח הקודם GTK / Qt / viit או להשתמש FFCrate באינטרנט. עבור המארח החדש, להתקין קוספוטור API, לוח, IME ופורטלים שולחניים.

### משטח והגדרה

עבור Wayland, לעזוב את שכבת הפלטפורמה עד המארח הרצוי מופיע ובדיקות. בקנה מידה מוסכם, גודל ומחזור חיים על פני השטח.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**בדיקת השינויים**

ניסיון מעורב DPI ושינוי מסך מלא.

[תיעוד הדוגמה](/he/libraries/desktop/)

### Input, מושב וקומפוזיציה

המרת אירועי קלט ובקשות IME לפרוטוקול סצינה.המארח אחראי לגרור, להתמקד, קלט ושחרור של פני השטח.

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

לבדוק את מתג הפריסה מקלדת ולהתמקד בחלון השני.

## בדקו את התוצאה

בדוק את הדחיסות השברירית, העתקה, דו-שיח מערכת, מיקוד, קורא מסך וחלונות מרובים.

## במה FFCrate תומך

FFCrate יש מארחים macOS / Windows / iOS / Android .לינוקס דורש חזרה נפרדת.

[תיעוד FFCrate](/he/libraries/desktop/) · [מקור ראשוני](https://wayland.freedesktop.org/docs/html/)
