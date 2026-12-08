# FFCrate

עקבו אחרי בקשות מתהליך הרינדור דרך preload ו־IPC לפני הסבת החלון הראשון.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | WindowSpec, Stage and WebView |
| `main, renderer, preload, ipcMain.handle` | סוג פעולה ו- WebView Boundary |
| תגובה, Vue או DOM ב-Reger | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files, חנות, schema Check |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### דפדפןWindow and Application window

חלונות, סטטוס ותפריט שלך תוכן תלוי Chromium, תחילה להשאיר אותו ב- WebView מבודד.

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

פתח את החלון השני ובדוק את הנושא, גדלים ואזורים של מיקוד.

[תיעוד הדוגמה](/he/libraries/desktop/)

### IPC, preload and command

Compare the operation after the host has verified the sender and decoded the payload. Pass a nonnegative integer to each implementation.

```javascript
function openOrder(id) {
  if (id === 0) throw new Error("Invalid order");
  return `Order ${id}`;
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

Invoke the operation with 42 and 0. Check the resulting label and the error.

### העברה של רכיבים

בחר מדריך ל- UI המקורי, להעביר מסלול אחד, לחסוך הרשאות ולעבוד מטפלי תהליכים מרכזיים עד שהגבול המתאים הוחלף.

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

בדוק את אותו המסך על macOS / Windows עם מקלדת ונושא.

### קבצים, חלוקת זכויות והגדרות

העתק את נתוני היישום באמצעות פורמט גרסה, להעביר את הסודות וההגדרות של המשתמש עם מתאםים שונים.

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

בדוק את ההשקה ללא קובץ הגדרות, גרסה לא מתאימה וגירסת משתמשים.

### חבילה, Installer ו Autoupdater

לאסוף את ה- Mobile וה- Installer, לבדוק את החתימה של המערכת ואת הנתיב של נתוני המשתמש. Auto-update לאחר בדיקות ההתקנה.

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

לבצע התקנה נקייה, ולאחר מכן לשדרג מהשחרור הישן.

[תיעוד הדוגמה](/he/libraries/pack/)

124,287 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/electron/electron)

## השוואה ל־FFCrate

### המונחים:

#### `Electron`

אלקטרון מפריד בין עיקרי, preload ו-Reper ומספק את הסביבה Chromium.

[תיעוד הפרויקט](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

חלון FFCrate Native שואב עץ Rust באמצעות המארח. Scene Logic ופקודות פלטפורמה יכולים להיות מקושרים ישירות או באמצעות ממשק מסוג.

[תיעוד FFCrate](/he/libraries/desktop/)

### משלוח של גירסאות שולחן העבודה

#### `Electron`

אלקטרון משתמש ערכת הכלים של האריזה שלה עבור פריטים ומתקין.

[תיעוד הפרויקט](https://www.electron.build/)

#### FFCrate

FFCrate מאגד גרסאות ניידות, באינטרנט ולא מקוון מפרויקט יחיד: מסך החבילה והתקנה בנוי על SDK משלו.

[תיעוד FFCrate](/he/libraries/pack/)

## תעדו את ההתנהגות המקורית

הממציא הראשי/preload/renderer, BrowserWindow, IPC, התפריט, דחיפה וזכויות הקובץ. Secure the Storage and הקיים Update Channel.

## הסבת התצוגה

החלפת הדפדפןWindow עם חלון FFCrate יליד, שמור על בחירת קבצים / מערכות אירועים מבחוץ.הזיז מסלול אחד. Leave תוכן עם DOM API ב מבודד WebView.

## נתונים ומארח

בחר גבול פקודה מתואם לחלוטין, המרת אחסון משתמשים תחת עותק של הפרופיל שלך.חתימה ו- Auto-update נודדים בשחרור נפרד עם רולבק.

## השוו בין שתי הגרסאות

בדוק את המקרה השני, מערכת ההפעלה פתוחה, קישורים, והפעלה מחדש, להתקין ולהציל את פרופיל המשתמש שלך.

[תיעוד הפרויקט](https://www.electronjs.org/docs/latest/tutorial/process-model)

## ספריות וכלים

- [Playwright](/he/migrate/electron/playwright/index.md)
- [electron-builder](/he/migrate/electron/electron-builder/index.md)
- [electron-store](/he/migrate/electron/electron-store/index.md)
- [electron-log](/he/migrate/electron/electron-log/index.md)
- [Tauri Updater](/he/migrate/electron/tauri-updater/index.md)
