# FluentAvalonia FFCrate

ארכיון תגיות: Partial Cover

1,630 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/amwx/FluentAvalonia)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | ColorRole ו- Typed Icon |

## הסבת התכונה

MatchView, שם, InfoBar ו- Fluent ערכות נושאים עם View, ניווט, טוסט וכובע מותאם אישית.

### ניווט, תוכן והגדרות

הזיזו את הראש, את התוכן שאתם חושפים, ואת מעמדו, ולאחסנו את הניווט והשכבת המודולאלית באופן עצמאי.

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**בדיקת השינויים**

פתח את ההגדרות, לשנות את הכרטיסיה וחזר.

[תיעוד הדוגמה](/he/components/disclosure/)

### נושאים ואיקוננים

מצבי ערכת נושא התאמה וגרסאות סמלים, בדוק את השמות הניגודיים והעסקאות הסימנטטיות.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**בדיקת השינויים**

בדוק את הנושא עם תפריט ההקשר פעיל.

[תיעוד הדוגמה](/he/libraries/theme/)

## בדקו את התוצאה

בדוק את גילוי הניווט ואת מערכת הסקאלה, חזור להתמקד ונושא על שני מארחים.

## במה FFCrate תומך

השתמש ערכת הנושא FFCrate עבור ממשק משותף והתאמה אישית של ההגדרות החזותיות שלך עבור הפלטפורמה הנכונה.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://github.com/amwx/FluentAvalonia)
