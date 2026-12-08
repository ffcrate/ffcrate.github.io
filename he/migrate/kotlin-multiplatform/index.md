# Kotlin Multiplatform FFCrate

בדקו את קבוצות המקור המשותפות והייעודיות לפלטפורמות לפני הסבת הממשק והשארת שירותי הפלטפורמה.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Composable, expect/actual` | Node ותכונה עם יישום |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | ניווט וסקוט |
| `SQLDelight, Ktor, serialization` | ffcrate-db, HTTP נמל, DTO |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### מתאם משותף UI ו- פלטפורמה

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun OrderRow(title: String, urgent: Boolean) {
    Row {
        Text(title)
        if (urgent) Text("Urgent")
    }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**בדיקת השינויים**

Toggle the flag and keep the enclosing row identity unchanged.

### מדינה צהובה וצילום

תמונה של המקור הופכת לקלט של הסצנה.חסוך את הערך הראשוני, הדבקות, ולהתחיל כללים אם UI תלוי בהם.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**בדיקת השינויים**

עדכון הערך לפני ואחרי העלייה והשווה את התמונה הסופית.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### מודולים והערות אזוריות

לשים דומיין משותף בספריית Rust, יישום במארחים, ושירות המחייב באזור צריך לשרוד כל עוד מסך או יישום.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

פקד שירות תיקון אחד ובדוק כי האזור של החלון הסמוך לא השתנה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### המונחים: law of Records

תן לכל אחד להקליט את המפתח שלו, להקליט ערכים מאוחסנים והשתקפות של אירועים מיושנים במהלך ההרס.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**בדיקת השינויים**

חזרה מן המסלול הנן, ולאחר מכן להפעיל מחדש את המארח עם המודל המשוחזר

[תיעוד הדוגמה](/he/libraries/routing/)

### SQL והובלת

שמור את הschema והפרוטוקול.הזיז את הגדרות SQL ו-HTTP תצוגת שגיאה במפורש. iOS ו- Android יכולים להשתמש בתאים תחבורה שונים.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**בדיקת השינויים**

לבדוק את בדיקות החוזה API וערכים לאחר העסקה.

19513 GitHub - כוכבי Multiplatform של 2026-12-04. [מקור אינדיקטור](https://github.com/JetBrains/compose-multiplatform)

## השוואה ל־FFCrate

### הפרדה של משותף ופלטפורמה

#### `Kotlin Multiplatform`

Kotlin Multiplatform שומרת קוד משותף ב-Main and Platforms בקבוצות קוד נפרדות.

[תיעוד הפרויקט](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate מפריד את מודל התחום Rust ומארח באמצעות חבילות Cargo. סצנה אחת נאספת במקומיים ובאינטרנט, ותפקודי המערכת נשארים בתאים.

[תיעוד FFCrate](/he/guides/project-structure/)

### מערכת UI Surfaces

#### `Kotlin Multiplatform`

Compose Multiplatform מספק משותף declarative UI ושילוב עם מיכל הפלטפורמה שלה.

[תיעוד הפרויקט](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

ה- FFCrate Embedded יכול להיות מחובר אל פני השטח הנשלט בהדרגה, הבעלים משדר את הקלט, ואת Rust סצנת שומרת על זהות המרכיבים והמודל.

[תיעוד FFCrate](/he/api/#ffcrate-brownfield)

## תעדו את ההתנהגות המקורית

למחוק את המריצה המשותפת / הממשקים והתלויים בפלטפורמה.מצא את הגבולות של Compose Multiplatform, בסיס, לקוח רשת, ו- XCFramework.

## הסבת התצוגה

יישום סצנה אחת משותפת Rust.קישור למטרות ניידים, שולחניות ואינטרנט במידת הצורך. בדוק את כללי הפריסה Compose בנפרד על פריסת הדפדפן.

## נתונים ומארח

שמור את הנתונים הקיימים של SQLDelight ו-URL. Leave your KMP לוגיקה עסקית מאחורי ממשק Native זמני, או להעביר מודול עם אותם בדיקות חוזה.

## השוו בין שתי הגרסאות

הפעל דגימה אחת על שני מארחים ניידים, לבדוק schema / transaction ייצוא וביטול, ולבדוק את קוריס וקישורים ישירים באינטרנט.

[תיעוד הפרויקט](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## ספריות וכלים

- [Multiplatform](/he/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [לקוח KTOR](/he/migrate/kotlin-multiplatform/ktor/index.md)
- [Kotlin Coroutines / Flow](/he/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [Coil](/he/migrate/kotlin-multiplatform/coil/index.md)
- [Koin](/he/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/he/migrate/kotlin-multiplatform/sqldelight/index.md)
- [המונחים](/he/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX Paging](/he/migrate/kotlin-multiplatform/android-paging/index.md)
