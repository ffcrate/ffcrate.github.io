# FFCrate

ארכיון תגיות: Partial Cover

19779 כוכבי GitHub ב-2026-12-4. [מקור אינדיקטור](https://github.com/radix-ui/primitives)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | פקודות מיקוד, כללי שכבה |

## הסבת התכונה

פתח מנוהל, גורם ומכלים לדיולוג / Popover / Tooltip ו- Layer/Portal. מפה להתמקד, קינון וסגירה מחוץ לאזור.

### פתח ופורטל

תן למדינת הפתיחה להיות שייך ההורה, להחליף את ההחזקה של צ'ילד עם גורם ברור וזיהוי פורטל.

`layers.rs`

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

**בדיקת השינויים**

מעביר את עורך הפורטל ובחזרה, וחוסך את הערך.

[תיעוד הדוגמה](/he/libraries/layers/)

### מקלדת, FocusScope ו- DismissableLayer

כתוב את סדר המיקוד, חסימת רקע ואת כללי הסגירה עם לחיצה מבחוץ עבור כל שכבה.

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

Check Escape, Tab, Touch and Return Focus to the Original Hack.

[תיעוד הדוגמה](/he/components/dialog/)

## בדקו את התוצאה

בדוק את הבריחה, להתמקד בחזרה, חפיפה שכבות, מגע ולהעביר אחד גלובליאד פורטל.

## במה FFCrate תומך

הדפוסים של רכיבי רכיב FFCrate שונים. ASChild DOM תכונות ו- Radix CSS בוחרים יש להחליף.

[תיעוד FFCrate](/he/libraries/layers/) · [מקור ראשוני](https://www.radix-ui.com/primitives/docs/overview/introduction)
