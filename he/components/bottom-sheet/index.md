# תחתית Sheet

פתחו לוח מלמטה עם מצבי עגינה, תוכן נגלל וטיפול במקלדת.

פלטפורמות - macOS , Windows , iOS , Android והאינטרנט.

[Storybook Controls](/playground/components/bottom-sheet/) · [דוגמה:](/playground/embed/components/bottom-sheet/)

Libraries are ffcrate-bottom-sheet .

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## דוגמה

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

## שיטות

- `new` (`(GlobalId, u64, &str, &[Detent])`) - מזהה פאנל, טווח פעולות, שם ומיקום זמין.
- `render` (`(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)`) - אוסף פאנל עם כובע, רשימה ומרתף.
- `update` ( `(&mut State, &Action, Size, Edges)`) - תהליכים גוררים ונופלים וחוזרים את האירוע המתואם.
- `mode` ( `Mode`) – Modal או לצמיתות שכבה זמינה.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape` (`bool`) - מבסס את הסיבות לסגירה באופן עצמאי.
- `sequential` (`bool`) - מגביל את הניציפ לעמדה השכנה.

### עמדות פאנל

הגדר Detent::Points או Detent::Fraction לפי סדר עולה, המדינה מאחסנת את האינדקס.בחר עמדה באמצעות נספח_to או לגרור את העט.

### מקלדת וגליגה

הפאנל עולה מעל המקלדת, והתוכן מגוללים בין הכובע הקבוע לבין המרתף, ולאחר שמסתתרים את המקלדת, הפאנל חוזר לעמדה שנבחרה.

### משטר ואירועים

Mode::Modal שומרת את המיקוד בתוך הפאנל. Mode::Persistent מאפשר לך אינטראקציה עם המסך. Change::Dismissed מדווח כי הוא סגר את הפאנל.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
