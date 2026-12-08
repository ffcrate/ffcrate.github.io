# FFCrate

הסבו את התצוגה של בקר UIKit אחד והשאירו קריאות מחזור חיים במארח המקומי.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `UIView, NSView, IBOutlet` | Node, Scene, Action IDs |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | View, Hosting Properties, Viewport |
| `UIViewController, NSViewController, NSObject` | Embedded, פקודות החלון, הקלד מטען |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db או חנות, ייבוא גרסאות |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### היררכיות של חלונות, נוף ובקרה

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### ביקורת: KVO ו- Host Calls

להסיר מטרות / פעולות ידועות לאירועים סצנות, KVOs חיצוני כדי לתקן ולירות נקיות. Remove מעקב כאשר מנותק.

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

להסיר את המכולה פעמיים ולבדוק עדכון אחד עבור הודעה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### פרופיל אוטומטי ומדידה

להסיר את סט המגבלות על גודל חלון מרובים.לנסח את הציר הראשי, גודל מינימלי ושלטון זרימה.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**בדיקת השינויים**

בדוק את שני המקומיים, את החתימה הארוכה ואת הסקאלה המשתנה.

[תיעוד הדוגמה](/he/libraries/layout/)

### Embedding, צירים ונתונים מקומיים

שמור את מיכל ObjC מעל הסצינה המוטבעת, בעלות שיא של נקודות ותרגום נתונים על הגבול, ומאפשר פקודות למערכת ידועה.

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

שלח תגובה נכונה ולא ידועה, בדוק את הסגר של הבעלים.

### NSManagedObject ו- File Export

לפענח את הסוג הישן בצד ObjC ולהכין יצוא נייטרלי של ערכים וגרסאות.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**בדיקת השינויים**

בדוק עבור גרסה לא מוכרת, חסר מפתח, וספורט מחדש לאחר התרסקות.

## השוואה ל־FFCrate

### תמונה בתוך האפליקציה

#### `Objective-C`

UIKit ו- AppKit הבעלים של חלונות, הגשה ונציגים.

[תיעוד הפרויקט](https://developer.apple.com/documentation/uikit)

#### FFCrate

Embedded מאפשר לך להציב סצנת Rust על פני השטח הנשלטת על ידי יישום קיים.הנציב ממשיך להחזיק את החלון, והאירועים בתוך הסצנה הם סוג של.

[תיעוד FFCrate](/he/api/#ffcrate-brownfield)

### נתונים ו-API מערכת

#### `Objective-C`

אובייקטים אובייקטיביים-C משדרים תוצאות באמצעות צירים וחסימות סיום.

[תיעוד הפרויקט](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

FFCrate יכול להשאיר בקשות מערכת לשכבת הילידים ולשלוח ערכים מוכנים למודל המשותף, אותו קוד דומיין משמש במארחים אחרים.

[תיעוד FFCrate](/he/api/#ffcrate-system)

## תעדו את ההתנהגות המקורית

מצא בעלים של UIViewController/NSWindow, ARC איזון, צירים, רשתות סלטור/KVO ואבני השלמת רקע.

## הסבת התצוגה

השאירו את הניווט המארח על הטייס ולחבר את ה- Embedded אל פני השטח הנשלט לאחר בדיקת ה-FFI. Delegates של האלמנטים הדחוף לדמיין כפעולה, המסך כסצינה.

## נתונים ומארח

להמיר NSString / NSData ל UTF-8 ו- Clear-Life buffers.כל שיחות מ-NSURLSssion ורקע נתונים הליבה מחזירות תורים לבעלים.

## השוו בין שתי הגרסאות

בדוק עבור NSNotification לאחר הסגירה, יירוט קלט מערכת, VoiceOver, בקר יצירה מחדש, ואין דליפות ממושכות.

[תיעוד הפרויקט](https://developer.apple.com/documentation/uikit)

## ספריות וכלים

- [אלמואש](/he/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/he/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/he/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/he/migrate/objective-c/appkit/index.md)
- [AVFoundation](/he/migrate/objective-c/avfoundation/index.md)
- [נתונים Core](/he/migrate/objective-c/core-data/index.md)
- [Metal](/he/migrate/objective-c/metal/index.md)
- [UIKit](/he/migrate/objective-c/uikit/index.md)
- [URLSession](/he/migrate/objective-c/urlsession/index.md)
