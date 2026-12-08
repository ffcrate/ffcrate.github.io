# Android FFCrate

הסבו מסך Compose ושמרו על הבעלות של מצב שהועלה. בדקו חזרה ואת שיטת הקלט ב־Android.

## Migration examples

- [Count glasses of water](/he/migrate/kotlin/water-counter/index.md)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Node Teams, רשימה וירטואלית |
| `rememberSaveable, StateFlow, ViewModel` | use_state ודימוי חיצוני |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect , Worklet , ביטול |
| `NavController, SavedStateHandle, Intent` | ניווט, DeepLinks, מודל הקלטות |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db ו-SAPD SQL |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### מתאים ומשתנים

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.key

data class Order(val id: Long, val title: String)

@Composable
fun Orders(orders: List<Order>) {
    Column { orders.forEach { order -> key(order.id) { Text(order.title) } } }
}
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**בדיקת השינויים**

Reorder two records with the same title and check that their identities stay distinct.

### זוכרים ו- ViewModel

שים טיוטה זמנית ב- Scope, לשחזר את הנתונים שעוברים פעילות בילוי ממקור חיצוני.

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

להפוך את המסך ולשחזר את הפעילות בנפרד משינוי המסלול.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### שיגור וקורטיקוינס

בנפרד את התוצאה של המבצע ממחזור החיים של המארח, לתת את מזהה ההשקה ואת הודעת ההתקדמות שייכת לאזור הספציפי.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**בדיקת השינויים**

התרחק מהמסך ולוודא שהתוצאה המאוחרת אינה תחליף ל-

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### נאווה, לא עקבי וחזרה

הזיזו את ההגדרות ואת מצב הציל של הרשומה. Android לא עקבי ישירות ל parsd של הקישור ואת הסצנה הנוכחית.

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

בדוק בחזרה עם מקלדת, פלט נורמלי ההשקה הקרה.

[תיעוד הדוגמה](/he/libraries/routing/)

### תרומות ומחזור חיים

קונסולת Consolidate והפעלה מארחת לתרחיש פתרון אחד. ציין נכים/לא נתמך ועיבוד החזרה של יישומים.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**בדיקת השינויים**

בהתחלה, לדחות את ההרשאה, ולאחר מכן להפעיל אותה דרך ההגדרות.

### חדר וגרסאות הצלה

קחו את ההעלאה הישנה והזיזו את שאילתות DAO עם פרמטרים. Explicitly להגדיר את הרגע כדי להודיע לצופים לאחר ביצוע.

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

בדוק כדי לעדכן את עותק הייצור עם הגרסה הקודמת.

23598 GitHub - Jetpack Compose דגימות ב 2026-12-04. [מקור אינדיקטור](https://github.com/android/compose-samples)

## השוואה ל־FFCrate

### מידות, רכיבים ומצב

#### `Kotlin / Android`

Jetpack Compose משתמשת בנתונים תאימות, Modifier ו- Android.

[תיעוד הפרויקט](https://developer.android.com/compose)

#### FFCrate

FFCrate אוספת את View ו- Node באמצעות תכונות Rust ומחלימים אותם לדגם הכולל של Android, iOS, שולחני ואינטרנט.

[תיעוד FFCrate](/he/libraries/layout/)

### אתגרים מערכתיים

#### `Kotlin / Android`

AndroidX WorkManager מטפל בעבודה מאוחרת עם מגבלות מערכת.

[תיעוד הפרויקט](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate מפריד את העבודה של התהליך מהמשימות המתוכננות של מערכת ההפעלה.הזירה יכולה לקבל תוצאות באמצעות הודעות ממותגות, שמירה על החלון בנפרד מהמנהל המשימה.

[תיעוד FFCrate](/he/libraries/worklets/)

## תעדו את ההתנהגות המקורית

בחר פעילות / פגיעה עם קובץ המדינה והחדר. לחץ על ערימה אחורית, שמירה על מצב, חרות חלון ופעולות עבודה.

## הסבת התצוגה

להחליף קידוד או XML עם Node ו- chos, זכור עם תמונה ברורה, NavHost עם ניווטStack ותוואי מטיפוס. Android פעילות משאירה מחזור חיים, גב והרשאה.

## נתונים ומארח

זרימה, חדר, ו WorkManager לנקוט בצעדים עצמאיים באמצעות אירועים קלים, SQLite, ו- OS משימות. Permissions ופילטרים המיועדים נשמרים ליד Android מחייב.

## השוו בין שתי הגרסאות

בדוק פינות, קר מתחיל דרך Intent, IME, לעבד מוות, מקבל עבודה רקע, ולדבר על Android.

[תיעוד הפרויקט](https://developer.android.com/compose)

## ספריות וכלים

- [אוקפיטפ](/he/migrate/kotlin/retrofit/index.md)
- [דגר / Hilt](/he/migrate/kotlin/hilt/index.md)
- [לקוח KTOR](/he/migrate/kotlin/ktor/index.md)
- [Kotlin Coroutines / Flow](/he/migrate/kotlin/kotlin-flow/index.md)
- [Coil](/he/migrate/kotlin/coil/index.md)
- [AndroidX Media3](/he/migrate/kotlin/media3/index.md)
- [ניווט AndroidX](/he/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX Paging](/he/migrate/kotlin/android-paging/index.md)
- [Jetpack Compose](/he/migrate/kotlin/jetpack-compose/index.md)
- [חדר חדר חדר](/he/migrate/kotlin/room/index.md)
- [WorkManager](/he/migrate/kotlin/workmanager/index.md)
