# Dialog

השאירו את מיקוד המקלדת בתוך הדיאלוג והחזירו אותו לפקד הפתיחה בסגירה.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/dialog/) · [דוגמה:](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## דוגמה

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## שיטות

- `new` (`GlobalId Title and content`) - מרכזים את הבר המודולאלי ומשתמש בתואר בשם.
- `on_dismiss` (`u64`) – אפקט הבקשה לסגר.
- `dismiss_on_outside` (`bool`) - מאפשר לך לסגור את הדיאלוג על ידי לחיצה על הרקע.

### הצורה הקצרה או הצורה המפורטת

תן לדיאלוג כותרת ספציפית ושתי פקודות מובנות.פתח אותה מ `Scene::update`.אחסון, חיסול וסגירה לשנות ערך מצב אחד במודל.

### ריכוז ופינה

תיבת דו־שיח פתוחה שומרת את מיקוד המקלדת בשכבה המודאלית. בסגירה המיקוד חוזר לאלמנט שפתח אותה. טפלו ב־`on_dismiss` כדי לאפשר סגירה באמצעות Escape.

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
