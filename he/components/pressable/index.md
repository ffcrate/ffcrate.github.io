# Pressable

אפשרו לתוכן מותאם להגיב ללחיצה ולהפעלה מהמקלדת.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/pressable/) · [דוגמה:](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## דוגמה

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## שיטות

- `action` ( `u64`) - הפעלתו על ידי מצביע או מקלדת.
- `enabled` (`bool`) - בין אם הצומת מעורב בעיבוד הפעולות.
- `ripple` ( `Color`) - צבע ההשפעה הדוחקת. `ripple` בחר אותו בנושא.

### תוכן בעלות

הקלד כרטיס קלפים עם תמונה ושתי חתימות.הוסף שם ברור דרך `accessible_name`, אם הטקסט הנראה חסר או לא נקרא.

### לחץ וגישה

תהליך `Press` במגרש.לחץ מאשר כאשר המדד שוחרר.ההורים מסתובבים לוקחים את ההתחלה מסתובבת.לגבולות ושלבים בודדים להתחבר GestureDetector.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
