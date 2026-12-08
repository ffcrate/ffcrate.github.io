# FFCrate

בחרו איזה תוכן יישאר ב־WebView ומפו את הפקודות שמגיעות למארח Rust.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | ffcrate-webview |
| `invoke, #[tauri::command], managed State` | פעולה, שירותים, הודעות מאומתות |
| `Tauri plugin, permissions` | חבילות מערכת ובקשה / Reply |
| `Tauri Store, appDataDir` | חנות, ffcrate-files , ייבוא גרסאות |
| `tauri build, updater, plugin store` | ffcrate-pack חתום על ידי מדד OTA |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### WebView, Window & UI

תסריטים נבחרים שניתן לבטא כצומתים משותפים.עבור משטחי HTML עם ממשקי API חשובים לדפדפן, בחרו WebView.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**בדיקת השינויים**

בדוק את החלונות הרגילים, הזמינות, ועמוד בנוי נפרד.

[תיעוד הדוגמה](/he/libraries/desktop/)

### צוותים, מדינה ויכולות

Compare the Rust operation registered with the host. Both return an order label for a positive ID and an error for zero.

```rust
#[tauri::command]
fn open_order(id: u64) -> Result<String, String> {
    if id == 0 { return Err("Invalid order".into()); }
    Ok(format!("Order {id}"))
}
```

`validated_order.rs`

```rust
fn open_order(id: u64) -> Result<String, &'static str> {
    (id > 0)
        .then(|| format!("Order {id}"))
        .ok_or("Invalid order")
}
```

**בדיקת השינויים**

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### Plugins ו- Nativeשאילתות

מארק המבצע, המארחים תמכו, והרשאות הנדרשות כדי לבחור תחליף לתסריט, כולל ביטול דיאלוג.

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

בדוק עבור יכולת לא זמינה וחזרה לאחר פעולה במערכת.

### חנות, הגדרות ונתוני משתמשים

הסר את יצוא המפתחות, להשאיר את הערכים הרצויים באחסון הישן לפני בדיקת הגרסה החדשה.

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

בדוק את הגרסה הלא ידועה, re-import וערך עם Unicode.

### אריזה וחתומה על עדכונים

בנפרד מזהה היישום, מפתחות החתימה, ואת השחרור הרגיל, ולשמור נתיב התאוששות קבוע עבור פריטים פגומים.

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

בדוק שתי מראות, חתימה לא נכונה ו-

[תיעוד הדוגמה](/he/libraries/ota/)

113,498 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/tauri-apps/tauri)

## השוואה ל־FFCrate

### חלון וגבול UI

#### `Tauri`

Tauri מחבר את ממשק האינטרנט במערכת WebView עם פקודות Rust.

[תיעוד הפרויקט](https://v2.tauri.app/concept/architecture/)

#### FFCrate

תאר את ממשק FFCrate ואת מודל התחום עם סוגים נפוצים של Rust עבור Native Canvas. theנבנה-in WebView זמין עבור מסכים אינטרנט מבודד.

[תיעוד FFCrate](/he/libraries/desktop/)

### העלאת הסיפוח

#### `Tauri`

מעדכן את החתימה של הפריטים ומשתמש חבילות פלטפורמה.

[תיעוד הפרויקט](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate בודק את האינדקס והחבילה החתומה, יכול לבחור את הגרסה החדשה ממספר מראות. GitHub Releases או Pages מתאימים כהפצת קבצים.

[תיעוד FFCrate](/he/libraries/ota/)

## תעדו את ההתנהגות המקורית

שימוש ברשימה, יכולות, חלונות, פקודות תוסף, פרוטוקול קבצים, ו- IPC. Define מה אתה צריך מלינוקס, שולחן עבודה ומארח נייד.

## הסבת התצוגה

בחר חלון FFCrate או נתיב אינטרנט. Embedd את החלק תלוי ב-HTML כמו WebView עם RPC מפורש להעביר את החלונות הנותרים ליישום ו- WindowCommand.

## נתונים ומארח

שימוש חוזר Rust פקודות באמצעות שירותים ולהפחית את קצה IPC.הגבלת הזכויות ברמת API, לשמור על תיקיות המשתמש, פורמטים וחתימת החבילה.

## השוו בין שתי הגרסאות

עבור כל חלון, לבדוק את גרר/דרופ, סגירת קישורים עמוקים, גרסה RPC לא מתאימה, ומודל אבטחה WebView.

[תיעוד הפרויקט](https://v2.tauri.app/concept/architecture/)

## ספריות וכלים

- [פקודות טיורי / WebView](/he/migrate/tauri/tauri/index.md)
- [Playwright](/he/migrate/tauri/playwright/index.md)
- [טיק דילוג](/he/migrate/tauri/tauri-dialog/index.md)
- [Tauri Updater](/he/migrate/tauri/tauri-updater/index.md)
- [Tauri Shell / Sidecars](/he/migrate/tauri/tauri-plugin-shell/index.md)
- [חנות Tauri](/he/migrate/tauri/tauri-store/index.md)
