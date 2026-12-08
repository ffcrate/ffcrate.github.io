# Switch

הדליקו או כבו הגדרה והציגו את מצבה הנוכחי.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/switch/) · [דוגמה:](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## דוגמה

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## שיטות

- `new` (`(U64, U64, text and bool)`) - מפתח, פעולה, חתימה ומדינה.
- `enabled` (`bool`) מאפשר לך לשנות את ההגדרות.

### הגדרות מיידיות

השתמש בפרומטרים כגון "הצג דירוגים."ב `Press` עדכון הערך של הכדור במודל וליישם את ההגדרה לשאר המסך.

### שם בר קיימא

החתימה מתארת את ההגדרה בשני המיקומים. in DOM הערך מתפרסם בנפרד באמצעות הסמנטיקה של החלפת.

[Rust API](/api/rust/ffcrate/struct.Switch.html)
