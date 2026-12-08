# AndroidX Paging FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | בקשה למפתח, ליזום ולתוצאה |
| `LazyPagingItems, itemKey, placeholders` | VirtualRows, מפתח שיא,eleton |

## הסבת התכונה

בנפרד מפתח PagingSource ו- RemoteMediator מהרשימה.פוסט דף סטטוס, שגיאות ותעודות זהות יציבות לזירה, הצג הורדת מיתרי FlashList.

### דף אינטרנט > טעינה

שמור מרחוקKey, גודל העמוד, שגיאות רענון / נספח נפרד. Deduplication של דפי חפיפה על ידי מזהה כניסה.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

הוסף דף משוכפל וחזרה לאחר טרור.

### פריטים Lazy ועגן

בנפרד מודל בעל המקום והרשומות הרשומות הרשומות.חסוך את העוגן על ידי מזהה כאשר עברו שינויים באינדקסים.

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

מבחן  עבר לגלול כאשר נטען לאט.

[תיעוד הדוגמה](/he/components/virtual-rows/)

## בדקו את התוצאה

החל להתרענן לאחר שתחבר מחדש, עבר מהמפתח הקודם, וחזר לאחר שנכשל.

## במה FFCrate תומך

וירטואליזציה היא שם.Paging Orchestration, ביטול בין-שאלה, וכתיבה מקומית של מסד נתונים נותרת מוחלת.

[תיעוד FFCrate](/he/libraries/layout/) · [מקור ראשוני](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
