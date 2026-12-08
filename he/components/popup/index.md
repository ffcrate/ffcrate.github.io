# Popup

פתחו שכבה קלה ליד הפקד שמשמש כעוגן.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/popup/) · [דוגמה:](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## דוגמה

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## שיטות

- `new` ( `(GlobalId, u64, impl Into<Node>)`) - מזהה שכבתי, מפתח עוגן ותכנים.
- `placement` (`Placement`) - צד מועדף של מיקום פאנל.
- `on_dismiss / pass_through_on_outside` (`u64 / bool`) - סגירת הפעולה והעברה חיצונית של קליקה.

### להדביק אלמנט אחד

שמור את המפתח של הכפתור והצג Popup כאשר הוא מופעל.המיקום מחושב יחסית לאזור הראוי של החלון.בדוגמה, בחר את הצד ולפתוח את השכבה.

### קליקים חיצוניים ומסגורים

עשה זאת `on_dismiss` כדי להסיר את השכבה מהעץ על Escape או לחץ חיצוני. `pass_through_on_outside(true)` מאפשר באותו לחיצה להפעיל פריט שכני.

[Rust API](/api/rust/ffcrate/struct.Popup.html)
