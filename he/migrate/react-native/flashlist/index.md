# FFCrate

ניתן להעביר ספרייה

7260 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/Shopify/flash-list)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | פלאשליסט: חדש ומפתחות לנתונים |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | VirtualRows, מדידת ושיקום העוגן |

## הסבת התכונה

העברת מזהה פריט, סוגי מיתרים, וגודל מוערך.התחל עם פלאשליסט, לבדוק וירטואלי רולס אם אתה צריך גובה משתנה, ולקיים את מודל העריכה למפתח המיתרים.

### מידע, מפתח ושורה

שמור את מזהה ואת הדרך שבה אתה מודד את השורות, לשמור על מצבים חזותיים על הרשומה. הגדר את הסוגים השונים של פריטים כפונקציה נפרדת.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**בדיקת השינויים**

Scroll דרך הקלטות מעורבות, ולאחר מכן לסדר מחדש את התוכן.

[תיעוד הדוגמה](/he/components/flash-list/)

### גובה הרשימה ועוגן

אם הגבהים שונים, השוו את הגירסה המדוייקת.הכנסות על העליונה מעובדות באמצעות המפתח של הרשומה גלויה ויציאה.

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

הכנס את השיא מעל הנוכחי, השווה את הגלולות לפני ואחרי.

[תיעוד הדוגמה](/he/components/virtual-rows/)

## בדקו את התוצאה

מדדו את הרשימה הארוכה ומלאו את קצב לאחר ההמראה המהיר, שמרו על המיקום בעת הוספת / קביעת הקו מלמעלה.

## במה FFCrate תומך

אלגוריתם של FlashList React אלמנטים אינם ניידים.

[תיעוד FFCrate](/he/components/flash-list/) · [מקור ראשוני](https://shopify.github.io/flash-list/)
