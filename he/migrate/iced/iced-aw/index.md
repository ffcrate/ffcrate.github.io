# FFCrate

ארכיון תגיות: Partial Cover

694 כוכבי GitHub 2026-12-04. [מקור אינדיקטור](https://github.com/iced-rs/iced_aw)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | שדה, בחר, מודל הכרטיסיה |

## הסבת התכונה

להרכיב את הכרטיסיות, בחירת תאריך וכרטיס המשמש.שוואת הגדרות ואירועים עם רכיבי FFCrate, ואפשרויות עיצוב נפוצות עם תפקידים סמנטיים.

### אלמנטים משתנים וירידה

צמצם את החשיפה, העוגן והסגירה למודל מפורש.כאשר אתה מעביר את העורך, שמור את GlobalId.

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

פתוח על גבי פאנל אחר ובדוק עבור החזרה להתמקד.

[תיעוד הדוגמה](/he/components/dialog/)

### מספר Input, SelectionList and Tabs

הזיזו את מספר הגבולות, צעד והמדינה הראשונית.Switch לשוניות כפעולה של אזור נפרד.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**בדיקת השינויים**

הזן את הערך מחוץ לטווח המותר וחוזר אל הכרטיסיה הקודמת.

## בדקו את התוצאה

בדוק את הכיוון של הכרטיס, את גודל השדות, את בחירת התאריך על ידי החצים ואת סגירת השכבה המודולית.

## במה FFCrate תומך

הווידג'טים וההגדרות שונות, בדקו את האפשרויות בנפרד.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://github.com/iced-rs/iced_aw)
