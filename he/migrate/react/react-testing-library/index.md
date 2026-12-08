# ספריית בדיקה: FFCrate

ארכיון תגיות: Partial Cover

19706 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/testing-library/react-testing-library)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate Harness, Accessible Role, Actions |
| `waitFor, findBy*, act` | Harness::tick, מדינות מפורשות של משאבים |

## הסבת התכונה

לשכתב את הבדיקות סביב השמות הזמינים, התפקידים ופעולות המשתמש.Do סצנות ב Testkit, להשאיר תסריטי דפדפן ב E2E.

### תוצאות חיפוש ואירועי משתמשים

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[תיעוד הדוגמה](/he/components/button/)

### ציפיות, נקיפות וסנכרוני

הפוך את ההמתנה לחידוש עם יצרן המבחן.בדוק את הציפייה, את התוצאה ואת הניקיון מבלי להתחבר לפרטים של העץ הפנימי.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**בדיקת השינויים**

לאחר היציאה, אין צורך לקבל טקסט חדש מהבקשה השלמה.

## בדקו את התוצאה

השווה את המיקוד הראשוני, טופס הגשת והצהרת שגיאה על אותו נתוני קלט.

## במה FFCrate תומך

בדיקות הספרייה DOM שאילתות נשארות חלות על דף האינטרנט.עבור מארח יליד, להשתמש בעץ הסימנטטי שלו.

[תיעוד FFCrate](/he/api/#ffcrate-testkit) · [מקור ראשוני](https://testing-library.com/docs/react-testing-library/intro/)
