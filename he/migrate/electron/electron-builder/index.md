# FFCrate

המונחים: Partialציפו

14,733 כוכבי GitHub 2026-12-04. [מקור אינדיקטור](https://github.com/electron-userland/electron-builder)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | Bundle ID, חבילה חתום, OTA |

## הסבת התכונה

התאמת AppId, חתימה על זהות, פרוטוקולים, משאבים, מותקין ו- Auto-update. לאסוף עם החבילה הניידת / מקוונת / offline שלך ואת מערכת החתימה שלך.

### מקרר ונייד

השוואת האדריכלות, להשאיר את המשתמש שיטת התקנה ברורה. לאסוף את רכיבי החתימה של הפלטפורמה מחוץ ל- UI.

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

בדוק את הקבצים במצב לא מקוון ורץ על מכונה נקייה.

[תיעוד הדוגמה](/he/libraries/pack/)

### חתימה, זיהוי יישומים ועדכונים

שמור את הזהות של העדכון או לספק עבור מעבר נתונים.בדוק התאמת גרסה / פלטפור על האובייקט.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**בדיקת השינויים**

התקן את המבנה הקודם ועדכן אותו עם אותו זהות.

## בדקו את התוצאה

בדוק את חבילת החנות / desktop שבו הוא נתמך, התקנה ראשונה, עדכון, להסיר.

## במה FFCrate תומך

מתכונים למטרה אלקטרון, לינוקס ומתקין קובצים אינם מיובאים.

[תיעוד FFCrate](/he/libraries/pack/) · [מקור ראשוני](https://www.electron.build/)
