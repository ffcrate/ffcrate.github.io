# DevTools

בדקו את העץ המחובר, ערכו ערכי Hook נתמכים ומדדו רינדור, זיכרון וקצב קריאות חוזרות לכל תהליכון.

macOS: Windows

בבניית ניפוי שגיאות, בחרו צומת מחובר כדי לבדוק את תאי ה־Hooks שלו ולערוך ערכים נתמכים. הפרופיילר רושם חישוב רכיבים ושינויים בעץ.

כל גרף מציג כמה קריאות תצוגה או לולאת אירועים הושלמו בשנייה בתהליכון. לזיכרון ולמספר התצוגות יש מונים נפרדים.

## התחלה מהירה

פרופיל דבק מהשורש של המאגר

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

פתחו את Counter ולחצו על Inspect. בחרו את CounterView ב־Components והקליטו את השינוי הבא ב־Profiler.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### חיבור ועץ

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) - מחבר את המפקח למארח ה- debug.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) - תמונות של העץ, המדינה והחישובים.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) שם וערך עבור העותק שנבחר.

### זרימת ומדידות

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) - מתעד את הזרם הנשלט על ידי היישום.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) - אוסף משוב ממחזור זרימת הדם.
- [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) אוספת את תדירות ביצוע ה-Callback.

## הגבלות

- לוח האינטרנט מוריד את הדרישהAnimationFrame הראשי זרם ועובדי אינטרנט רשומים.בארח המקומי, זרמים משלהם נראים לאחר סקר ההרשמה.
