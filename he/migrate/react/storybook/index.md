# Storybook → FFCrate

המונחים: Partialציפו

91,873 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/storybookjs/storybook)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `CSF, args, decorators` | סצינה, היסטוריה קלטות, תיקון |
| `play, viewport, addons` | FFCrate Testkit ו- Storybook על ידי מארח |

## הסבת התכונה

להעביר כל סיפור CSF לסצינה עם נתונים ואפשרויות צפויים. השתמש במדריך משותף עבור שולחן העבודה ו-DOM, לכתוב תסריטי פלטפורמה שבו אתה רוצה אותם.

### סיפורים ופרמטרים

להחליף ארגים עם קלטות ממותגות, מעצבנים עם הקליפה הכללית של הסצנה, ולהדגיש את המצבים הקודמים של טעינה / סודיות / טרור כאפשרויות.

`storybook.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

**בדיקת השינויים**

פתח קישור ישיר למצב השגיאה וחזר על המארח הילידים.

[תיעוד הדוגמה](/he/libraries/storybook/)

### אינטראקציות, תמונות ופלטפורמות

קישור את התסריט לצומת או לסימן תפקיד וגודל קבוע.עבור דוגמאות פלטפורמה, מתעד את המארח נתמך.

`preview.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

**בדיקת השינויים**

בדוק את המיקוד, הקליקים והמסגרת של סיפור אחד על פלטפורמות נטען.

[תיעוד הדוגמה](/he/libraries/preview/)

## בדקו את התוצאה

בדוק את כתובת ה-URL ההיסטוריה, ערכת נושא, מקלדת וזמינות.קישור למסגרת ההשוואתית למארח ולגודל.

## במה FFCrate תומך

הבקרים, העיצובים והתוספות מ-JS אינם טוענים.קחו את הגדרות ההיסטוריה ו- Testkit במקום.

[תיעוד FFCrate](/he/libraries/storybook/) · [מקור ראשוני](https://storybook.js.org/docs/writing-stories)
