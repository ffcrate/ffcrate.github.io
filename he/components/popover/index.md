# Popover

הציגו לוח עם כותרת ותוכן אינטראקטיבי ליד עוגן.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/popover/) · [דוגמה:](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## דוגמה

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## שיטות

- `new` (`(GlobalId, key, name and other words Node`) – עצמי-layer, עוגן, שם ותכנים.
- `placement` (`Placement`) - המפלגה ביחס לעגן.
- `on_dismiss` (`u64`) - מבקש לסגור את הפאנל.

### פרטים ליד הקלטה

הצג סיכום קצר או פעולות קשורות לצד הכפתור.תן לפאנל כותרת ותוכן קומפקטי.

### מצב שכבה

שמור על מצב הפתיחה במצב והסיר Popover לפי פעולה `on_dismiss`. כדי להוכיח כי דורש תגובה לפני חזרה לתוך הרקע, השתמש Dialog.

[Rust API](/api/rust/ffcrate/struct.Popover.html)
