# FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | ColorRole, Theme and Host Mode |

## הסבת התכונה

כותרות העדפות העברה, ניווט פיצול ומצב לא מקוון כדי להקליד בקרה ותצוגה הסתגלותית.חסוך את שינוי הנושא הרגיל ואת קיצורי דרך מקלדת.

### פאנלים ודיאלוגים

להמיר את ההגדרות לחלקים ולשמור את סדר המקלדת.עבור ערימה הסתגלות, למדוד את גודל החלון העבודה.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**בדיקת השינויים**

בדוק את הגדרות ובריחה באישור

[תיעוד הדוגמה](/he/components/dialog/)

### נושאים ומערכת העדפות

אסימוני העברה וסימנטיקה המדינה. העדפת המערכת מוחלת ברמה המארחת, וריאציות מקומיות מוחלות בעץ.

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

משנה את הנושא במהלך דיאלוג פתוח.

[תיעוד הדוגמה](/he/libraries/theme/)

## בדקו את התוצאה

בדוק את החלון הצר והרחב, לחזור מפרטי מידע וטכנולוגיות מסייעות להתמקד.

## במה FFCrate תומך

מראה GNOME ו- libadwaita widgets דורשים עיצוב משלו או שימור GTK.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
