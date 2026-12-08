# RadioGroup

שמרו בחירה אחת בקבוצה ואפשרו לעבור בין האפשרויות עם מקשי החצים.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/radio-group/) · [דוגמה:](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## דוגמה

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## שיטות

- `new` (`(U64, text, Iterable<Radio>)`) - מפתח קבוצתי, שם ואפשרויות על מנת ניווט.
- `Radio::enabled` (`bool`) - כולל את האפשרות של החלפת הטרמינל מהניווט המקלדת של הקבוצה.

### מודל אחד לבחירה

Select `checked` כל אחד Radio בהשוואה ל-ID של האפשרות הנבחרת.כאשר אתה לוחץ, הקלד את ה-ID כך שהאינדיקטורים מתעדכנים בו זמנית.

### מקלדת

ב DOM הקבוצה לוקחת עמדה אחת בסדר הטב.הנורה מעבירה את המוקד ואת הבחירה על ידי האפשרויות הזמינות.תנו לקבוצה שם, למשל, "אינדקס".

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
