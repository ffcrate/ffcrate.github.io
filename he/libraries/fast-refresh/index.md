# Fast Refresh

טענו מחדש סצנת Rust תואמת בזמן הפיתוח, כשהמארח המקומי שומר על מצבו.

macOS - Windows .

מארח הפיתוח עוקב אחר חבילת הסצנה ובונה אותה מחדש באופן מצטבר. הוא טוען את המודול החדש אחרי בדיקת ABI.

בעריכת תצוגה או מטפל, שמרו על מפתחות וטיפוסי מצב תואמים. שינוי במארח או ב־ABI של הסצנה דורש בנייה חדשה של המארח.

## התחלה מהירה

macOS או Windows · פרופיל דבוג

```sh
cargo run --locked --offline -p ffcrate-gallery
```

במארח המקומי, השאירו את הטקסט בשדה ולאחר מכן שינו את החתימה לגלריה/סצנה.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! { <Column gap={8.0}>
        <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
        <Button key={replace} action={replace} label="Switch view version"/>
    </Column> }
}
```

## Rust API

### אחסון וחיבור

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) מרשם את הנתיבים כדי לעקוב אחריהם במהלך הפיתוח.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) - מחליפה את יישום הסצנה עם אסיפה תואמת מוכנה.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) - מייצא את נקודת הקלט של מודול ההחלפה.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) - נותן המארח הזדמנות לקבל עדכון סצנה.

## הגבלות

- לאחר שינוי ה-ABI, יש צורך להגדיר מחדש את סוגים המארחים או את מקורות המארחים המקומיים.השפעות מקומיות מופעלות ומקלטות שוב לאחר החלפת הבמה בהצלחה.
