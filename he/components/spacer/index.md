# Spacer

השאירו רווח קבוע או מלאו את השטח שנותר.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/spacer/) · [דוגמה:](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## דוגמה

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## שיטות

- `width / height` (`f32`) - גודל המרווח הקבוע.
- `flex` (`f32`) - נתח של חלל חופשי לאורך ציר ההורה.

### מקום קבוע

השתמשו ב־`width(20.0)` בין שני פריטים ב־Row או ב־`height(12.0)` בתוך Column. `gap` מתאים לריווח אחיד בכל הקבוצה.

### מקום גמיש

אחד `flex(1.0)` בין הכותרת והכפתור יזיז את הכפתור אל הסף.שני הפסוקים גמישים עם שוויון שווה ממוקדים את התוכן ביניהם.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
