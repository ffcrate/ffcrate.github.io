# FFCrate

צורך מתאם

10,258 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/swiftlang/swift-package-manager)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Package.swift, targets, products` | חבילות Cargo, תכונות ופרופילים |
| `binaryTarget, resources, swift build` | ffcrate-pack ושחרור הניתן לעריכה |

## הסבת התכונה

מטרות נפרדות סוויפט, משאבים ודגל פלטפורמה.מודולים Rust משותפים ממוקמים במרחב העבודה Cargo, המארח סוויפט נותר על ידי הבעלים של זכויות ונבנה של מטרות ה- Xcode שלה.

### מטרות, מוצרים ותכונות

עבור כל מטרה, להחליט אם המארח Native Swift נשאר או עובר Rust .הזיז את היקף המשאבים ואת סוג הפלט פריטים.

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

בדוק את חבילת היעד, גירסה וזמינות של משאבים.

### אמנות וחתימה

CI צריך לשחרר קרגו בינארי, ואם יש צורך, פגז פלטפורמה להציל את החתימה והגרסה של היישום בתיקי הפלט.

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

לבצע התקנה נקייה מחפץ חדש.

[תיעוד הדוגמה](/he/libraries/pack/)

## בדקו את התוצאה

בדוק את ארכיון Xקוד עם אדריכלות נכונה, דמויות, בניית מספר שבילי משאבים.

## במה FFCrate תומך

חבילות Swift מחוברות רוחב הפס המארח של הפרויקט.אין תלות במשרה חיצונית בגרף השחרור FFCrate.

[תיעוד FFCrate](/he/guides/project-structure/) · [מקור ראשוני](https://www.swift.org/package-manager/)
