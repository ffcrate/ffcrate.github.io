# Progress

הציגו התקדמות, או ציינו שעבודה נמשכת כשאין ערך כולל ידוע.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/progress/) · [דוגמה:](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## דוגמה

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn progress(cx: &mut Scope<'_>) -> Node {
    let percent = use_state(|| 25_u32);
    let advance = on_press(|e| percent.update(e, |n| (n + 25).min(100)));
    view! {
        <Column gap={12.0}>
            <Progress key={18} value={*percent.get() as f32 / 100.0}
                      text={format!("{}%", percent.get())}/>
            <Button key={advance} action={advance} label="Added 25%"/>
        </Column>
    }
}
```

## שיטות

- `value` ( `f32`) - המספרים הסופיים מוגבלים בטווח 0.
- `size` (`ProgressSize`) - גובה 4, 8 או 12 פיקסלים לוגיים.
- `text / label` (`impl Into<String>`) - חתימה ושם נגיש נפרד.
- `color / loading` ( `ColorRole / bool`) - תפקיד לשפוך צבע ואנימציה פס.

### כמות ידועה

לדוגמה, עבור 60 מתוך 100 רשומות שימוש `value(0.6)`.בסיום לציין איזה תהליך מתבצע.

### כמות לא ידועה

שמור את הערך ריק כל עוד השרת מכין את התוצאה והגודל הפעיל אינו ידוע. `loading(true)` מוסיף את השורות בחלק המלא כאשר החלק כבר ידוע.

[Rust API](/api/rust/ffcrate/struct.Progress.html)
