# Slot

החליפו את מסך הילד כשהפריסה שמסביב וה־Hooks שלה נשארים מחוברים.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/slot/) · [דוגמה:](/playground/embed/components/slot/)

## JSX

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn example(cx: &mut Scope<'_>, route: &View, page: Node) -> Node {
    let id = GlobalId::new(cx.action("outlet"));
    Slot::new(id).render(cx.model(), route, (), page, |_, outlet| {
        view! { <Column gap={12.0}>
            <Text text="Accountability" bold={true}/>
            {outlet}
        </Column> }
    })
}
```

## דוגמה

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn route_slot(cx: &mut Scope<'_>) -> Node {
    let details = use_state(|| false);
    let switch = on_press(|e| details.update(e, |value| !value));
    let route = if *details.get() {
        "/details/"
    } else {
        "/overview/"
    };
    let view = View {
        window: cx.window(),
        route: route.into(),
    };
    let title = if *details.get() {
        "Project Atlas details"
    } else {
        "Project overview"
    };
    let page = view! { <Text text={title} bold/> };
    let shell_title = knob(cx, "slot", "label");
    let shell = Slot::new(GlobalId::new(45)).render(cx.model(), &view, (), page, |_, outlet| {
        view! {
            <Column gap={10.0}>
                <Text text={shell_title} bold/>
                <Input key={46} placeholder="Enter the note in the common panel."/>
                {outlet}
            </Column>
        }
    });
    view! {
        <Column gap={10.0}>
            {shell}
            <Button key={switch} action={switch} label="Change the screen"/>
        </Column>
    }
}
```

## שיטות

- `Slot::new` (`GlobalId`) - מזהה פגז נפוץ בחלון.
- `render` (`model, view, inputs, page, layout`) - הגדר את הדף במיכל הפריסה הכללי.
- `dispatch` ( `model, action, commands, layout`) - פעולות Transmits לאזור הפגז.

### ציון כללי

הניחו את הכותרת, התפריט או העורך לצד `outlet`.עברו דף חדש כאשר המסלול משתנה ותשמרו אותו `GlobalId` עבור הפריסה המשותפת.

### גבול העדכון

FFCrate להשתמש מחדש בגדי בנייה עד שהכניסות שלה ואת הערכים של המודל לקרוא.אם נקודת התפריט הפעילה משפיעה על המראה של הגדי, להעביר אותו ל `inputs`.

### ניווט קבצים

יצוא את התכונה `layout` מתוך `_layout.rs` והניח את העברה Slot לתוך העץ. `Match::render_layouts` מניח את הטבלאות על הקלוגים. בהיסטוריה של הפריטים של קובץ, החלפת סיכום ופרטים שומרת על הבלק ג'ק, המחשב ואת הסיבוב של שני היומנים.

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
