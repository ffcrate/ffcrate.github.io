# SwiftUI - FFCrate

הסבו מצב וכריכות של מסך SwiftUI אחד. חברו את שירותי המערכת דרך מתאמים.

## Migration examples

- [Filter favorite places](/he/migrate/swift/favorite-places/index.md)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `View, body, ViewBuilder` | Node, Rust טיעונים |
| `@State, @Binding, @Observable` | use_state, פעולות ותמונות |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | עבודה, השפעה עם ניקוי, תוצאה |
| `ForEach(id:), List, LazyVStack` | Stable Node Key, FlashList, VirtualRows |
| `NavigationPath, sheet, navigationDestination` | ניווט ואבחון / Botom Sheet |
| `UIHostingController, NSHostingView, representable` | Embedded ו- Native Fiter |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db, SQL, Model Closhot |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### SwiftUI View & ViewBuilder

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```swift
import SwiftUI

struct OrderRow: View {
    let title: String
    let urgent: Bool

    var body: some View {
        HStack {
            Text(title)
            if urgent { Text("Urgent") }
        }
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

### מדינה, התכנסות והתבוננות

להפוך את הבעלים של הערך המשתנה במפורש.תן את הפוסטר את התמונה ואת הפעולה של ההקלטה במקום Binding, ואת האובייקט הגדול שנצפה דרך חנות חיצונית.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**בדיקת השינויים**

שני המסכים יכולים לשנות את המסנן באופן עצמאי.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### איכות הסביבה והתלויות

בנפרד את הגדרות התצוגה משירותי היישום. עבור ההקשר הנן, שמור את הכלל הספק הקרוב ביותר ואת ערך הגיבוי.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**בדיקת השינויים**

השווה ספקים חיצוניים ופנימיים בעת מעבר לשינויים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### משימות, ביטולים ו-MainActor

ביצוע פקודה עם מזהה כניסה, עבודה רקע שולח מטען בבעלות.מנהל הסצנה חל רק על האירוע בפועל.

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

התרחקו לפני שהמשימה מסתיימת ופותחת מחדש את המסך עם קלטות אחרות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### עבור כל אחד, רשימה וזהות

Borrow a domain ID. for swipe פעולות וקבוצות, לתאר את ההתנהגות ולהתמקד בנפרד.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**בדיקת השינויים**

מזיזים את השורות, משנים את הדינמיקה, ובדקו את המגילה לכניסת המקורית.

[תיעוד הדוגמה](/he/components/flash-list/)

### ניווט ומצגת

התאמת ערכי הניווט לרשומות הערימה, הסדין למצב השכבה הבודד. השתמש בפרמטרים שניתן לתקן את המסלול.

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

פתח את השיא ואת גיליון, לסגור אותם בסדר הפוך, לבדוק את ההתאוששות של הטיוטה.

[תיעוד הדוגמה](/he/libraries/routing/)

### UIKit, AppKit and Host

לזהות מי אחראי על מחזור חיים, גודל ונגישות. ב- חומים, לטפל בפקודות סצנה במיכל והודעות גבול מסוג מפורשות.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

לבדוק את ההכנסה, מיקוד וסגירה של המסך המובנה בעת סגירת החלון.

### Swift Data ו- Core Data

ייצוא ערכים עסקיים וזיהוי קישורים מפורש באמצעות פורמט גרסה. עבור תוכנית חדשה, לבדוק הגירה בעסקאות.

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

פתח עותק של נתוני מערכת היחסים הישנה וחזר על הייבוא.

70,664 GitHub) כוכבי סוויפט ב-2026-12-04. [מקור אינדיקטור](https://github.com/swiftlang/swift)

## השוואה ל־FFCrate

### ממשק משותף עבור מערכות שונות

#### `Swift / SwiftUI`

SwiftUI מתאר ייצוגים ברורים ומקשר אותם עם מודל בולט על פלטפורמות אפל.

[תיעוד הפרויקט](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

FFCrate מאפשר לך להשתמש בעץ Rust ומודל על Windows, Android ובדפדפן, והצלת מערכות Apple מתקשרת בתאים הפלטפורמה.

[תיעוד FFCrate](/he/libraries/core/)

### מעמד המעבר

#### `Swift / SwiftUI`

SwiftUI נקשרת המדינה לייצוג זהות ומספקת ערימה ניווט משלה.

[תיעוד הפרויקט](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

ב- FFCrate, המדינה של כל ביקור במסלול היא שיא ערימה נפרד, והובלת העורך מ GlobalId בין שכבות חוסכת עותק של זה.

[תיעוד FFCrate](/he/libraries/routing/)

## תעדו את ההתנהגות המקורית

מארק המדינה, Binding, Observation, סביבה, ניווט, ו- Swift Data לרשום כאשר משימות בוטלו, אשר פקודות דורשות מייקטור, וכיצד המסמך מאוחסן.

## הסבת התצוגה

תאר את מסך Node ואת אירועי הסצינה. Binding לדמיין הן נתונים ופעולה. Putהקשר או Services::scope בקצה העץ הנן. שמור את UIKit / AppKit מחייב בעל פני השטח.

## נתונים ומארח

השאירו SwiftAPI עם זכאות ונציג ב Xcode-target, לעבור על ערכי הגבול FFI שלך עם מיומנות מפורשת. בדוק זמינות של APIs על פי גרסת OS.

## השוו בין שתי הגרסאות

ב-iPhone ו- macOS, אם יש צורך לבנות על שתי המערכות, לבדוק את VoiceOver, Dynamic Type, מקלדת, קישור עמוק וביטול כאשר אתה סוגר את החלון.

[תיעוד הפרויקט](https://developer.apple.com/documentation/swiftui)

## ספריות וכלים

- [אלמואש](/he/migrate/swift/alamofire/index.md)
- [SDWebImage](/he/migrate/swift/sdwebimage/index.md)
- [המלך דייג](/he/migrate/swift/kingfisher/index.md)
- [SnapKit](/he/migrate/swift/snapkit/index.md)
- [אדריכלות משלימה](/he/migrate/swift/swift-tca/index.md)
- [מנהל החבילה Swift](/he/migrate/swift/swift-package-manager/index.md)
- [AppKit](/he/migrate/swift/appkit/index.md)
- [AVFoundation](/he/migrate/swift/avfoundation/index.md)
- [שילוב](/he/migrate/swift/combine/index.md)
- [נתונים Core](/he/migrate/swift/core-data/index.md)
- [Swift Concurrency](/he/migrate/swift/swift-concurrency/index.md)
- [תגית: Swift Observation](/he/migrate/swift/swift-observation/index.md)
- [SwiftData](/he/migrate/swift/swiftdata/index.md)
- [UIKit](/he/migrate/swift/uikit/index.md)
