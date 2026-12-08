# VeeValidate FFCrate

ארכיון תגיות: Partial Cover

11255 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/logaretm/vee-validate)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useField, defineField, validateOnBlur` | שדה ומדינת מלוכלכים / |
| `useForm, handleSubmit, useFieldArray` | Rust מודל, מפתחות יציבים, שגיאות |

## הסבת התכונה

התאמת שדה שדה ושדהRAray עם מפתחות יציבים, שגיאות נתיב, וערכים ראשוניים.בחר את המודל המלוכלך/ממוזג ושולח מטפל.

### ערך שדה, מטושטש ואימות

שמור את הטקסט ואת הסוג וכתוצאה מכך נפרד. עבור מטושטש, לרשום את חוק הסימון הרגע.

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

הזן את הערך הלא נכון ולבדוק את התגובה לפני ואחרי שינוי המיקוד.

### תוצאות ורשימות

קישור שגיאות שרת מזהה שדה, כולל קבוצות חוזרות.Do a Local Check לפני הגשת.

`form.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

**בדיקת השינויים**

להסיר את אלמנט המערך ולוודא כי שגיאות נשארות עם הרשומה הנכונה.

[תיעוד הדוגמה](/he/components/form/)

## בדקו את התוצאה

להסיר את האלמנט האמצעי של המערך ולוודא כי השם, השגיאה וההתמקדות שייכים לתחום הנכון.

## במה FFCrate תומך

בדיקות מעגלים ותשובות סינכרוניות מבוצעות על ידי מודל היישום.

[תיעוד FFCrate](/he/components/form/) · [מקור ראשוני](https://vee-validate.logaretm.com/)
