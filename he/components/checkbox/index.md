# Checkbox

הציגו מצב מסומן, לא מסומן או חלקי, למשל בפקד בחירה של הכול.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/checkbox/) · [דוגמה:](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## דוגמה

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## שיטות

- `new` (`(u64, u64, text, impl Into<CheckState>)`) - מפתח, פעולה, חתימה ומעמד.
- `CheckState` ( `Unchecked / Checked / Mixed`) - שלוש מדינות של האינדיקטור: ה-DOM משתמש בערכים שקריים, אמיתיים ומעורבים.
- `enabled` (`bool`) - זמינות מעבר.

### בחירה עצמאית

שמור את המוניות במודל.ב `Press` מחושב מחדש את הערך ולהעביר אותו לרינד הבא.כמה מוניות בצורת ניתן לשנות באופן עצמאי.

### מצב מעורבב

הצג `CheckState::Mixed` בכותרת הרשימה כאשר חלק מהשורות נבחרים.הכלל הבא של הקליק מגדיר את היישום, למשל, בחר את כולם אם רק חלק אחד נבחרה.

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
