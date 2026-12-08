# ScrollView

גללו קבוצת רכיבים ושמרו על המיקום כל עוד המכל מחובר.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/scroll-view/) · [דוגמה:](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## דוגמה

```rust
use ffcrate::{Node, hooks::Scope, view};

fn scroll_view(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=60)
        .map(|i| view! { <Text text={format!("Entry {i:02}")} height={25.0}/> })
        .collect();
    view! {
        <ScrollView class="p-2 bg-surface" key={10} height={159.0} gap={7.0}>
            {rows}
        </ScrollView>
    }
}
```

## שיטות

- `key` (`u64`) - מזהה אזור Scrolling.
- `height / flex` (`f32`) - מגביל את גודל חלון הגלולות.
- `on_scroll_end` (`u64`) - הפעולה של Scroll End ב- Native ser.It יכול לבוא ב- הראשון לעשות אם כל התוכן מתאים.

### גודל אזור התצוגה

הגדירו `height` או הקצו `flex(1.0)` במכולה שגובהה מוגבל. השורות יכולות להיות בגבהים שונים ולכלול רכיבים אינטראקטיביים.

### גלילה ועיבוד מחדש

השתמשו ב־`key` קבוע כדי לשמור על מיקום הגלילה בעת עדכון הסצנה. למאות שורות אחידות בגובה קבוע השתמשו ב־FlashList או ב־VirtualRows.

### גלילה אינרציאלית במסך מגע

בתצוגת iOS או Android גררו את הרשימה ושחררו במהירות. ב־iOS התוכן נמשך מעבר לקצה וחוזר בהדרגה. ב־Android 12 ומעלה התוכן נמתח בקצה. נגיעה נוספת עוצרת את התנועה.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
