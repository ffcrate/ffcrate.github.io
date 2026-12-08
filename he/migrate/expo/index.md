# FFCrate

שמרו את שמות הנתיבים ובדקו לכל מודול Expo את היכולת וההרשאה הדרושות במארח.

## Migration examples

- [Choose and preview a photo](/he/migrate/expo/pick-photo/index.md)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### ניתוב מבוסס קבצים, פרמטרים ופריסות

Read the matched id from your route table. Both pages format positive decimal IDs in JavaScript's safe integer range.

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function OrderPage() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const number = Number(id);
  const valid = /^\+?\d+$/.test(id) && Number.isSafeInteger(number) && number > 0;
  return <Text>{valid ? "Order " + number : "Order not found"}</Text>;
}
```

`positive_order.rs`

```rust
fn positive_order(id: &str) -> ffcrate::Node {
    let title = id
        .parse::<u64>()
        .ok()
        .filter(|n| (1..=9_007_199_254_740_991).contains(n))
        .map_or_else(|| "Order not found".into(), |id| format!("Order {id}"));
    ffcrate::view! { <Text text={title}/> }
}
```

**בדיקת השינויים**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### העברת מסך אחד

העבירו את תצוגות React Native ואת מצב המסך. שמרו על נתיב הכניסה כדי לעבור מסך אחד בכל פעם.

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

השוו את הטקסט, הלחצנים והפעולות הזמינות ב־Android, ב־iOS ובדפדפן.

### הרשאות ותצורה ילידית

רשמו את רשומות המניפסט, הזכאויות ומפתחות plist שכל תוסף תצורה מוסיף. אמתו אותם בבנייה הילידית. עדכנו את הממשק לפי מצב ההרשאה שמוחזר בזמן הריצה.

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

בדקו התקנה נקייה, דחיית הרשאה ופעולה שהמארח אינו תומך בה. בקשו את ההרשאה שוב ובדקו את הממשק.

### תצוגה מקדימה של מצלמה וסריקת ברקודים

תנו למסך לנהל את הפעלת המצלמה ושמרו על מפתח תצוגה מקדימה יציב. טפלו בתוצאות הסריקה כפעולות של המסך וסגרו את ההפעלה כשיוצאים.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**בדיקת השינויים**

סרקו קוד QR. צאו מהמסך לפני סיום סריקה שנייה ובדקו שהמצלמה שוחררה.

### קבצים, SQLite ואחסון מאובטח

תכננו בנפרד העברת קובצי משתמש, רשומות SQLite וסודות. בדקו גרסאות סכימה ונסו ייבוא לפני העברת האפליקציה לאחסון החדש.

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

ייבאו פעמיים עותק של נתוני הגרסה הקודמת. השוו מזהי רשומות ובדקו שהייבוא השני לא יצר כפילויות.

### עבודת רקע והשהיית אפליקציה

השתמשו ב־`Worklet` לעבודה בתוך אפליקציה פועלת. לעבודה לאחר השהיה, השתמשו במתזמן מערכת או בממשק העברה נתמך ושמרו את מצב המשימה.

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

בטלו משימה כשהאפליקציה פעילה. בכל מערכת נתמכת, העבירו את האפליקציה לרקע ובדקו אם הפעולה המנוהלת בידי המערכת מתחדשת.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### פרופילי בנייה ומתקינים

שייכו לכל פרופיל פלטפורמה, זהות חתימה ותכולת חבילה. בנו עם Cargo ובצעו אריזת שולחן עבודה או שליחה לחנות כשלב הפצה נפרד.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**בדיקת השינויים**

התקינו את החבילה הלא מקוונת בלי רשת. הפעילו את האפליקציה והשוו את הגרסה להפצה שבחרתם.

[תיעוד הדוגמה](/he/libraries/pack/)

### ערוצי עדכון וחתימת חבילות

פרסמו חבילות חתומות ל־macOS ול־Windows והפנו את האפליקציה לאתרי המראה של הערוץ שלה. הפיצו קוד נייד בר־הרצה דרך ערוץ ההפצה של הפלטפורמה.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**בדיקת השינויים**

השביתו אתר מראה אחד, נסו חבילה עם חתימה לא תקינה והפסיקו התקנה. ודאו שהאפליקציה עדיין נפתחת.

[תיעוד הדוגמה](/he/libraries/ota/)

53,983 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/expo/expo)

## השוואה ל־FFCrate

### כבישים

#### `Expo`

נתב אקספו בונה דפים וניווט מקבצים, תומך בקישורים עמוקים ובתוואי משותף למארחי מובייל ואינטרנט.

[תיעוד הפרויקט](https://docs.expo.dev/router/introduction/)

#### FFCrate

FFCrate מקשר את מסלול הקובץ לסוגי Rust ומאחסן את המדינה במקרה מסך.ניתן לפתוח מסלול אחד ב- Storybook למארחים שונים.

[תיעוד FFCrate](/he/libraries/routing/)

### משלוח שולחן העבודה

#### `Expo`

‏EAS Build בונה קובצי אפליקציה. EAS Update מפיץ JavaScript ומשאבים לבניות עם גרסת סביבת ריצה תואמת.

[תיעוד הפרויקט](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

ב־macOS וב־Windows, מנגנון OTA של FFCrate מוריד ומאמת את חבילת המחשב החתומה בשלמותה. בחרו אריזה ניידת, מקוונת או לא מקוונת.

[תיעוד FFCrate](/he/libraries/ota/)

### מודולים OS

#### `Expo`

מודולים אקספוספקים API של JavaScript למכשירים, להחלטות ולמדיה.

[תיעוד הפרויקט](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate מספק Rust-methods ו התגובות מטיפוס של מארחים מקומיים. BuildProperties בודקים את הערכים במניפסט, ואת המטרה של האינטרנט יכול לבחור את יכולות הדפדפן הזמינות.

[תיעוד FFCrate](/he/api/#ffcrate-build-properties)

## תעדו את ההתנהגות המקורית

קח רשימה של מודולים Expo*, App., config plugins, תחומים קשורים ופרופילי EAS בנפרד לכתוב מה באמת עובד רק בבנייה.

## הסבת התצוגה

העבר פריסת נתב אחד ומסך כדי להגיש מסלולים, ניווט, וסצינה.כאשר פועל בקרבת מקום, התוכנית הישנה של קישורים נפתחת חייב לשרת את המארח הנוכחי.

## נתונים ומארח

הרשאות Distribute ולבנות מפתחות ב- BuildProperties ו- פלטפורמה מתבטאות. Match Exמודולs API לחוזה ולארח מערכת מסוגנן.החלפת משימות EAS עם מדרגות CI שלך.

## השוו בין שתי הגרסאות

איסוף חפצי מבחן חתומה, לבדוק שדרוג עם נתונים קיימים, קשר עמוק לאחר התחלה קרה, תרחיש הכחשת הרשאות.

[תיעוד הפרויקט](https://docs.expo.dev/versions/latest/)

## ספריות וכלים

- [תגובה אינדיאנית Reanimated](/he/migrate/expo/reanimated/index.md)
- [FlashList](/he/migrate/expo/flashlist/index.md)
- [תגית: Native Gesture Handler](/he/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/he/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/he/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/he/migrate/expo/expo-router/index.md)
- [הודעות Extifications](/he/migrate/expo/expo-notifications/index.md)
- [עדכון EAS / EAS](/he/migrate/expo/expo-updates/index.md)
- [Expo Image](/he/migrate/expo/expo-image/index.md)
- [מצלמה אקספו](/he/migrate/expo/expo-camera/index.md)
- [מיקום EXPO](/he/migrate/expo/expo-location/index.md)
- [מצגת SQLite](/he/migrate/expo/expo-sqlite/index.md)
- [Exportmanager / רקעTask](/he/migrate/expo/expo-task-manager/index.md)
- [Expo AuthSession](/he/migrate/expo/expo-auth-session/index.md)
- [הדפסה Exput Print](/he/migrate/expo/expo-print/index.md)
- [EAS Build / Send / Workflows](/he/migrate/expo/expo-build/index.md)
- [חשיפה ל-Expot Video](/he/migrate/expo/expo-av/index.md)
