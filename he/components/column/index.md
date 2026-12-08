# Column

סדרו רכיבי ילד בטור עם מרווח משותף.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/column/) · [דוגמה:](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## דוגמה

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## שיטות

- `gap` (`f32`) - מרחק בין בלוטות הבת בפיקסלים לוגיים.
- `align` ( `Align`) - היערכות הפוכה של בלוטות הבת.
- `flex` (`f32`) - נתח החלל החופשי שצומת מקבל בזרם ההורה.

### זרם וירטואלי

אוסף את שדה החתימה, הכניסה וההצגה בלוק אחד `gap` קובע פער בין השכנים ו `padding` משאיר את השדות על קצות העמודה כולה.

### חלוקת המקום

הגדירו `flex(1.0)` בחלק הנגלל כדי שימלא את המקום שבין הכותרת לסיומת. בעמודה, `Align` קובע את היישור האופקי.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
