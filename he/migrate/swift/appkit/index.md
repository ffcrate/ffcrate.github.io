# FFCrate

SDK צריך מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | אירוע פעולה, ElementRef |

## הסבת התכונה

שמור את הכרטיסיה, NSWindow, ותפריטים למארח הראשון.Redescribe the Node. Reacter שרשרת ולהעביר את הפקודות המערכת ליישום / WindowCommand לאחר בדיקה.

### חלון, ארגז כלים ותפריט

נניח את AppKit chrome ואת התוכן. בדוק את התפריט Native, מודל הפעלה ורב-window.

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

ממקדים את המיקוד בין החלונות ומכנים את הפקודה מתפריט ההקשר.

[תיעוד הדוגמה](/he/libraries/desktop/)

### שרשרת תגובה ותגובה ראשונה

קישור לפענוח פעולות אל החלון.מקד את המארח למפתח הצומת.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**בדיקת השינויים**

לאחר שחלון הילדים נסגר, המוקד חוזר אל החלון של ההורה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את קיצורי דרך Cmd, הזן סוגים, מסכי DPI מרובים וסגרת חלון עם דיאלוג מערכת פעיל.

## במה FFCrate תומך

צד שלישי NSView, מסמך זרימת עבודה, ונספחים דורשים מחייב.

[תיעוד FFCrate](/he/libraries/desktop/) · [מקור ראשוני](https://developer.apple.com/documentation/appkit)
