# חומר ngular / CDK FFCrate

ארכיון תגיות: Partial Cover

25053 GitHub) חומר וכוכבי CDK ב-2026-12-04. [מקור אינדיקטור](https://github.com/angular/components)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | Popup/Popover, Dialog and Focus Teams |

## הסבת התכונה

Redescribe טפסים שדות, overlay /portal, התפריט, הכרטיסיה ו גליל וירטואלי. עבור שולחן CDK ו DragDrop, לבדוק ffcrate-table ו ffcrate-dnd . Highlight אסימונים וצפיפות בשכבת הנושא.

### שדה טפסים, בחירת ושולחן

הזיז את התווית, את הרמז, את המסנן ואת הבחירה. עבור שולחן, להגדיר את מודל העמודה ואת הסוגים בנפרד.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**בדיקת השינויים**

בחר באפשרות מהמקלדת ובדוק את תיאור השגיאה.

[תיעוד הדוגמה](/he/components/select/)

### CDK Overlay, A11y and Focus

להחליף את הפורטל עם גבול שכבתי והתמקדות. קואורד, רקע וחזרה לגורם.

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

לבדוק את ה- Tab, הבריחה ושני שכבות מקוננות.

[תיעוד הדוגמה](/he/components/dialog/)

## בדקו את התוצאה

בדוק להתמקד ובריחה בOverlay, תווית / ligaments, גרר וירידה אימות כאשר מאוחסנים.

## במה FFCrate תומך

CDK יש פרימיטיביים חסרי ראש עם הפרטים שלהם, וכל שילוב מורכב הוא סיפור נפרד.

[תיעוד FFCrate](/he/libraries/layers/) · [מקור ראשוני](https://material.angular.dev/)
