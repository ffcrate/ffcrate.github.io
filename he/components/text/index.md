# Text

הציגו תווית, פסקה או כותרת עם הגופן וגלישת הטקסט שהפריסה צריכה.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/text/) · [דוגמה:](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## דוגמה

```rust
use ffcrate::{Node, hooks::Scope, view};

fn text(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column gap={7.0}>
            <Heading level={2} text="Project summary" font_size={22.0} bold/>
            <Text text="Recent updates and activity by project" wrap/>
        </Column>
    }
}
```

## שיטות

- `text` (`impl Into<String>`) - תוכן הטקסט.
- `font / font_size / bold` (`String / f32 / bool`) - Headset, size and saturation.
- `wrap` (`bool`) - שובר את הטקסט למספר שורות לאורך רוחב הצומת.

### טיפוגרפיה

שימוש `heading(level)` עבור הכותרות של המסמך ו `label()` עבור הטקסט הרגיל. `font_size`, `bold` ו `color_role` לנהל את הציור ללא קשר לסמנטיקה HTML.

### חתימות ארוכות

סובב `wrap(true)` ולתת להורים רוחב מוגבל Select משמעות התפקיד של הצבע כך שהחתימה שומרת על ההתנגדות המתאימה בעת שינוי הנושא.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
