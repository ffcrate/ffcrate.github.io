# FlashList

ציירו את החלק הגלוי ברשימה ארוכה מערכי FlashItem בעלי מפתח.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/flash-list/) · [דוגמה:](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## דוגמה

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## שיטות

- `items` (`Iterable<FlashItem>`) - רשומות על מנת להציג.
- `row_height / overscan` (`f32 / usize`) - גובה שורה שווה ומספר קווי חילוף.
- `action` (`u64`) - פעולה של ה-ITPO עבור כניסה לחופה.

### נתונים במקום עץ

העברת כל רשומה `FlashItem` עם מזהה קבוע, שם ושורה שנייה.בדיקה ביצועים אתה יכול ליצור מקור מספר דרך `numbered`.

### פעילות וייצור

Renderer פותח את החלון הנראה ומספר קווים אחוריים.כאשר אתה לוחץ, לקרוא `Action::item`, כדי לקבוע את ההקלטה לאחר סיווג או מסנן.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
