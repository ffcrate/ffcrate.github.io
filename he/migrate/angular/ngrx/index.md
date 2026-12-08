# FFCrate

ארכיון תגיות: Partial Cover

8,339 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/ngrx/platform)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | סוג הודעה, צמצום ומוטיבציה |
| `createEffect, EntityAdapter, ofType` | שליטה, רלוונטיות של השאילתה והאינדקס |

## הסבת התכונה

פעולה משמעותית (Dephasize Action) צמצום ואפקט תופעות לוואי. Save Action replay, העברת מנויים לדימויים הניתנים להגדרה, להציב IO ביצוע מאחורי השירות.

### חנות, פעולות ובחירת

כבו את המעברים והנורמליזציה, השאירו את הבוחרים נקיים ומקדישים רק את היקרים.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**בדיקת השינויים**

להפעיל את תמליל פעולות קלט ולהשוות את התוצאה.

### השפעות, יעילות וטעויות עיבוד

צור קשר עם IO לאירוע ספציפי והזהות. שמור על מפתח האיסוף וטעות התפעול של הרשת ענף נפרד של המודל.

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

בדוק את ביטול ההורדה הקודמת ואת היעדר איסוף משוכפל.

## בדקו את התוצאה

הפעל מחדש יומני פעולה, ביטול אפקט, ועדכון אחד ההיקף הקן.

## במה FFCrate תומך

NgRx קוד דור, אפקטים אינטגרציה, ומחסנית devtools אינם ניידים. השתמש DevTools FFCrate עבור מצב שלב.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://ngrx.io/guide/store)
