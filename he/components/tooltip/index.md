# Tooltip

הציגו הסבר קצר בריחוף או במיקוד מהמקלדת.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/tooltip/) · [דוגמה:](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## דוגמה

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## שיטות

- `new` (`(GlobalId, u64, impl Into<String>)`) - טיפ מזהה, מפתח עוגן וטקסט.
- `Node::key` (`u64`) - מפתח יציב, מפורש מועבר לעגן.

### תוספת קצרה נוספת

Link Tooltip לחצן המפתח להסביר את יחידת הפעולה או מדידה.ההוראות הנדרשות כדי למלא את הטופס מופיעות ב- visible `Field::help`.

### דרכים לפתוח

הצג את המדד או הפוך את המוקד על ידי הכפתור. כדי לתקשר עם הכפתורים והקישורים, השתמש Popover.

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
