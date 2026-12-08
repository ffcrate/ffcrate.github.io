# Flutter_test / אינטגרציה_test FFCrate

המונחים: Partialציפו

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate Harness, Tick, Tap ו-Smantics |
| `integration_test, golden, Semantics` | Storybook, Testkit ו- Real Hosts |

## הסבת התכונה

לאסוף את הסצינה ואת הסימנטיקה ב Testkit, לקבוע את זמן Tick המפורש ובדיקות מצב / כביש. משטחים מערכת, מקלדת והודעות לבדוק סימולטורים או מכשירים.

### עקיצות ומגע

ליצור סצנה עם תיקון וזמן קבוע.חפש את האלמנט על ידי תפקיד / שם ולהעביר את הפעולה למארח הבחינה הרגיל.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**בדיקת השינויים**

לאחר לחיצה, הטקסט הזמין של הכפתור צריך להשתנות.

[תיעוד הדוגמה](/he/components/button/)

### ניווט, תמונות וסמנטיקה

בצע תרחיש אחד על חסר ראש, ולאחר מכן לאשר את המיקוד הילידים וחזר על המכשיר. עבור מסגרות זהב, ללכוד גדלים ונושא.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**בדיקת השינויים**

בדוק את החזרה לדראפט ולקרוא על ידי קורא המסך.

[תיעוד הדוגמה](/he/libraries/routing/)

## בדקו את התוצאה

שחקו במבחן באמצעות הקש/input/scroll והשוואה בין תמונות עם אותם גדלים, גופנים ופלטפורמה.

## במה FFCrate תומך

Flutter זהב לא תואם עם כל גורם אחר.אתה צריך ציון FFCrate.

[תיעוד FFCrate](/he/api/#ffcrate-testkit) · [מקור ראשוני](https://docs.flutter.dev/testing)
