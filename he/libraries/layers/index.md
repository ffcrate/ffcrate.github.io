# שכבות צפות

עַגנו חלונית או הסבר לפקד, פתחו דיאלוג מודאלי או העבירו תוכן שכבר מחובר לעץ אל פורטל.

macOS: Windows

חלונית נפתחת לפי העוגן וגבולות החלון. דיאלוג מודאלי משאיר את מיקוד Tab בתוכו ומחזיר אותו בסגירה.

השתמשו ב־`GlobalId` יציב כדי להעביר תוכן מחובר באותו חלון. `Scope::render_retained` משתמש שוב בתת־העץ אם ערכי הקלט שווים.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

בחלקי, לקחת את בלקג'ק, לחץ על עורך Move ולבדוק אם הטקסט והמחשב נשמרים.

## JSX

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### אוברלי

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) Modal שכבת עם מיקוד מוגבל.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) - שכבת פופ-אפ ליד העוגן.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) - לוח טיד עם ראש.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) - טיפ בעת מיקוד או הצבעה.

### העברה וההגירה

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) הר את הקשר בעץ או בשכבה נפרדת.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) זהות הרכיב בין ההורים של אותו חלון.
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) עמדה מועדפת של הפאנל ביחס לעגן.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) שומרת את הנוף המחושב בקלטות מתאימות.

## הגבלות

- אחד GlobalId מתאים לתיק פעיל אחד בחלון.כאשר העברת, שמור את סוג החוט ואת המפתחות ברורים.
