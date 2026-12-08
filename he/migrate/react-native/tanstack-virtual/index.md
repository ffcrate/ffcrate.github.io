# FFCrate

ארכיון תגיות: Partial Cover

7,226 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/TanStack/virtual)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | VirtualRows, קו גודל ותצוגה |
| `scrollToIndex, getItemKey, scrollOffset` | פלאשליסט, מפתח והתחלה |

## הסבת התכונה

העברת מפתחות מחרוזת יציבים, overscan ו עוגן מיקום. השתמש בVirtualRows באותו גובה, להתחיל עם פלאשליסט עבור רשימות פשוטות.

### חלון וירטואלי ומדידה

שמור את העליות ואת גודל הערכה שבו הם משפיעים על UX. עבור גובה משתנה, לאשר את המדידות לאחר שינוי גודל החלון.

`virtual_rows.rs`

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

**בדיקת השינויים**

לעומת רשימת הגלולות המהירה של

[תיעוד הדוגמה](/he/components/virtual-rows/)

### אנקן ותוכנות לגלול

קישור לאינדקס לדגימה הנוכחית.כאשר מוכנסים על העליונה, לשחזר את המיקום על מזהה והטיה יחסית.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**בדיקת השינויים**

מסנן חצי מהרשימה, חזור אל הרשומה הקודמת.

[תיעוד הדוגמה](/he/components/flash-list/)

## בדקו את התוצאה

הכנס את השורות מעל האזור הנראה למדוד את הקפיצה לגלול חזור עם כמה גבהים שורות.

## במה FFCrate תומך

אם ה-Virtualizer המקורי מודד אלמנטים שרירותיים, להעביר את כללי המדידה והיציאה בנפרד.

[תיעוד FFCrate](/he/libraries/layout/) · [מקור ראשוני](https://tanstack.com/virtual/latest)
