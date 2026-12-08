# FFCrate

ארכיון תגיות: Partial Cover

129,902 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/shadcn-ui/ui)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `components.json, CSS variables, cva` | ערכת נושא, ColorRole, Elementments |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## הסבת התכונה

לעבור את קוד המקור שנוצר בפרויקט שלך. Bring the Design to תפקידים, גרסאות להגדרות Button/View. Dialog ו- Dropdown מהרכיבים שלך.

### מקורות ואלקטרונים

קראו את הרכיבים המקוריים בתוך היישום. Variants שנצמדו דרך cva, לעבור על תכונות ופונקציות Rust משלך.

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

משווים גרסאות חזותיות ומדינות מתפוררות בשני הנושאים.

[תיעוד הדוגמה](/he/libraries/theme/)

### תחליף ידני של רכיבים

לאסוף את אותה קבוצה של FFCrate nodes ובדוק את המטפלים, ואת הרישום של צד שלישי כבר לא קורא את הקוד החדש.

`bottom_sheet.rs`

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

**בדיקת השינויים**

בדוק את הפתיחה, אינטראקציה עם המקלדת וסגירה של השכבה.

[תיעוד הדוגמה](/he/components/bottom-sheet/)

## בדקו את התוצאה

בדוק את מצב המקלדת, את הניגוד בין שני הנושאים ואת השולחן על מסך נייד קטן.

## במה FFCrate תומך

רישום Packet וייבוא אוטומטי של רכיבי UI אינם ניידים.

[תיעוד FFCrate](/he/libraries/theme/) · [מקור ראשוני](https://ui.shadcn.com/docs)
