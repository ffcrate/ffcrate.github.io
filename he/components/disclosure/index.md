# גילוי

הרחיבו או כווצו קטע תוכן באמצעות כפתור מסומן.

פלטפורמות - macOS , Windows , iOS , Android והאינטרנט.

[Storybook Controls](/playground/components/disclosure/) · [דוגמה:](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## דוגמה

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## שיטות

- `new` ( `u64, u64, u64, label, content`) - Header ו- bar Key, פעולה, כותרת ותוכן.
- `open` (`bool`) – מצב של גילוי.
- `duration_ms` (`u32`) - משך החשיפה, הסגר והסיבוב.
- `enabled` ( `bool`) - מנהל את הזמינות של מנהל הפעולה.

### גילוי וסיבוב

גובה התוכן ואותו סמל מונפשים. חזור על שינויים דחופים בכיוון הנוכחי.עם העדפה המערכת לתנועה מופחתת, המעבר הושלם באופן מיידי.

### סטטוס והתמקדות

יד על ראש יציב ומפתחי בר. `open` במהלך הסגירה, מצב התוכן נשמר, והאלמנטים שלה חדלים להתמקד ולפעול.

### הסכם

תן לי כמה. `Disclosure` ב `Accordion` הבעלים של המדינה בוחר אם חלק אחד או יותר פתוחים.

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
