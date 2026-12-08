# StickySidebar

הצמידו סרגל צד לשולי התצוגה בזמן גלילת התוכן.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/sticky-sidebar/) · [דוגמה:](/playground/embed/components/sticky-sidebar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, filters: Node, results: Node) -> Node {
    view! {
        <Row class="gap-4">
            <StickySidebar key={cx.action("filters")} width={180.0} spacing={(12.0, 12.0)}>
                {filters}
            </StickySidebar>
            <View class="flex-1">{results}</View>
        </Row>
    }
}
```

## דוגמה

```rust
use ffcrate::{Node, hooks::Scope, view};

fn sticky_sidebar(cx: &mut Scope<'_>) -> Node {
    let count = knob(cx, "sticky-sidebar", "rows")
        .parse::<u16>()
        .unwrap_or(18);
    let height = knob(cx, "sticky-sidebar", "height")
        .parse::<f32>()
        .unwrap_or(210.0);
    let filters: Vec<_> = (1..=9)
        .map(|i| view! { <Text text={format!("Filter {i}")} height={20.0}/> })
        .collect();
    let results: Vec<_> = (1..=count)
        .map(|i| view! { <Text text={format!("Entry {i}")} height={28.0}/> })
        .collect();
    view! {
        <ScrollView key={11} height={height}>
            <Row gap={10.0}>
                <StickySidebar key={12} spacing={(6.0, 6.0)} width={103.0}>
                    <View class="p-2 bg-control" gap={6.0}>{filters}</View>
                </StickySidebar>
                <View class="flex-1 gap-2">{results}</View>
            </Row>
        </ScrollView>
    }
}
```

## שיטות

- `new` ( `(u64, impl Into<Node>)`) - מפתח לא אפס ותכנים שרירותיים.
- `spacing` ( `(f32, f32)`) - פריטים מן הקצה העליון והנמוך של אזור הגלולות הנראה.
- `Node::width` (`f32`) - רוחב פאנל לאחר המרה לצומת.

### Scroll עם תוצאות

כשתוחף את הפאנל, הוא עובר מיד לצד הפאנל עד שהראש שלו יוקם.

### לוח קצר וארוך

הקלד מסננים קומפקטיים כדי להשוות התנהגות.הניח את לוח הצדדים בתא מרווחת Row או Grid עם תוצאות.גובה התא קובע את הגבול של התנועה.

[Rust API](/api/rust/ffcrate/struct.StickySidebar.html)
