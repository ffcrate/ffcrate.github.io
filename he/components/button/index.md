# Button

הפעילו פעולה מכפתור עם תווית או סמל והציגו מצב טעינה בזמן שהיא רצה.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/button/) · [דוגמה:](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## דוגמה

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

## שיטות

- `new` ( `(u64, u64, impl Into<String>)`) - מפתח הכפתור, מזהה פעולה לעיתונות וטקסט גלוי.
- `variant` (`ButtonVariant`) – הצבע והמשקל החזותי של הפעולה.
- `size / shape` ( `ButtonSize / ButtonShape`) - Density and shape. Pill and Square זמינים גם כן.
- `enabled / loading` ( `bool / bool`) - זמינות והשלמת מועדות.
- `selected` (`bool`) - הערך הנוכחי של הפקודה שהועברה.
- `leading / trailing` (`Node`) - הסמל לפני או לאחר החתימה.
- `touch_target` (`bool`) - מגדיל את האזור הקליק המינימלי.
- `align_content` (`Align`) - מיקום Horizontal של טקסט ואיקוניקונים בתוך הכפתור.

### סגנונות

השתמשו ב־`Primary` לפעולה הראשית, ב־`Secondary` או ב־`Outline` לכפתורים סמוכים, ב־`Ghost` לפעולה פחות בולטת וב־`Danger` למחיקה. הסגנונות משתמשים בתפקידי הצבע של ערכת הנושא הפעילה.

### גודל וקלט במגע

הגדלים `Xs` עד `Xl` זמינים בגבהים של 22, 26, 32, 38 ו־44 פיקסלים לוגיים. `touch_target` מגדיל את שטח הלחיצה ל־48. לכפתור ברוחב מלא השתמשו ב־Column מתוח. לרוחב קבוע הגדירו `width` ב־Button.

### מצבים

`loading(true)` משאיר את הטקסט גלוי ומונע הפעלה חוזרת עד לסיום הפעולה. `enabled(false)` משבית את הפעולה ומעמעם את הכפתור. העבירו את מצב הפעולה הניתנת להחלפה באמצעות `selected`.

### סמלים ומקלדת

`leading` מציב את הסמל לפני הטקסט, ו־`trailing` אחריו. לכפתור ללא טקסט גלוי, העבירו `icon={<Icon …/>}` והגדירו שם נגיש ב־`label`. בדפדפן וביישום מקומי אפשר להפעיל את הכפתור בעזרת Enter או מקש הרווח.

[Rust API](/api/rust/ffcrate/struct.Button.html)
