# VirtualRows

ציירו את הטווח הגלוי ברשימה בגובה שורה קבוע ובעיצוב שורה מותאם.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/virtual-rows/) · [דוגמה:](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## דוגמה

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

## שיטות

- `row_height` (`f32`) - גודל מיתר קבוע לאורך ציר הגלולות.
- `overscan` (`usize`) – מילואים של שורות לפני ואחרי השטח הנראה לעין.
- `children` (`Iterable<Node>`) – מארק של כל קו.

### תוכן הקו

שלח דרך `children` כרטיסים, תאים או כפתורים קומפקטיים.שאל `row_height` עם התוכן הגבוה ביותר בראש כך שקוורי השכונה ימשיכו את אותו צעד.

### הגבול של וירוטליזציה

הסצנה מעבירה את העץ של כל הקווים.הפרדה והבלבול מתבצעים עבור קווים וערים נראים.מפתחות של כפתורים אינטראקטיביים נלקחים מחוץ ל-ID ההקלטה.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
