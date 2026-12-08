# Radio

הציגו אפשרות בקבוצה שבה ניתן לבחור רק אחת.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/radio/) · [דוגמה:](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## דוגמה

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## שיטות

- `new` (`(U64, U64, text and bool)`) - מפתח, פעולה, חתימה וסימן בחירה.
- `enabled` (`bool`) - האם ניתן להפעיל את האפשרות?

### אחת האפשרויות

כדי לבחור את המערכת המלאה, בחר RadioGroup, שלח כל מזהה נקודה ותשמור את זהה שנבחר במודל.

### נקודה פתוחה

אם פעולה אינה זמינה, שמור על התווית גלויה והגדרה `enabled(false)`.במעבד הקבוצה, השתמש `Action::target` כדי לזהות את הפעולה.

[Rust API](/api/rust/ffcrate/struct.Radio.html)
