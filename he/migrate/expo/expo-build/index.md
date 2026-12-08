# EAS Build / Deliverflows FFCrate

סיקור חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `eas.json, Build Profiles` | פרופיל Cargo, BuildProperties, מערכת חתימה |
| `EAS Submit, Workflows` | ffcrate-pack וצוותי CI |

## הסבת התכונה

להעביר את המשתנים והממצאים של כל פרופיל eas.json ל- CI. לאסוף את השחרור של Cargo, להגדיר את הפרמטרים המארחים הניידים ב-Retchos וחתום עם הפלטפורמות.

### פרופילים ותלויים

להעביר את פרופיל הבנייה לפלטפורמה מפורשת / חתימה / נקודות זכות בחירה. פריטים לבדוק בנפרד עבור המארח.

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

בדוק את החבילה עם הפלטפורמה והגרסה שנבחרה.

### חבילות נופש ו- CI

איסוף dev/release בצעדים נפרדים, היכנס ונשלח לערוץ הפלטפורמה. בדוק באינטרנט / offline/portable על מכונה נקייה.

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

השווה את הגודל והרכב של הפריטים וההתקנה ללא רשת.

[תיעוד הדוגמה](/he/libraries/pack/)

## בדקו את התוצאה

התקן את הפריט על מכונה נקייה, לבדוק את השני לבנות על גבי הראשון ולהשוות את התוכן לא מקוון / מקוון / מכירות.

## במה FFCrate תומך

כלי אריזה ו- On-premises זמינים.שירות החווה Assemblage, הזנת מניות ושחרור זרימות עבודה הם מותאמים בנפרד.

[תיעוד FFCrate](/he/libraries/pack/) · [מקור ראשוני](https://docs.expo.dev/build/introduction/)
