# FFCrate

ארכיון תגיות: Partial Cover

9841 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/MahApps/MahApps.Metro)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | נושא: ColorRole, Class |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## הסבת התכונה

העברת משאבים למילון הצבעים והתפקידים.תרשום את MetroWindow, Flyouts ואפשרויות דיאלוג מותאמות אישית, ולאחר מכן להעביר אותם ל- WindowSpec ושכבות.

### נושאים, מבטאים ומשאבים

להזיז מבטאים ותפקידים, לבדוק בהירות וניגודיות ללא קשר לנושא המערכת.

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

פתח את אותו פאנל בנושאים קלים ואפלים.

[תיעוד הדוגמה](/he/libraries/theme/)

### MetroWindow, Flyouts and Dialogs

התאמת חלונות chrome ואת סדר השכבות, כולל המקלדת והסגירה.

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

לבדוק את המהלך, למקסם את ההתמקדות ולחזור מ Dialog.

[תיעוד הדוגמה](/he/components/dialog/)

## בדקו את התוצאה

בדוק את הניגוד של הנושא הפעיל, החלון עם עוד DPI ואת המעבר של להתמקד לעוף.

## במה FFCrate תומך

חזותיים המבוססים על פלטפורמה וצורה המדויקת של בקרה ידרוש התאמה אישית.

[תיעוד FFCrate](/he/libraries/theme/) · [מקור ראשוני](https://github.com/MahApps/MahApps.Metro)
