# FFCrate

ארכיון תגיות: Partial Cover

44,933 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/react-hook-form/react-hook-form)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `register, Controller, defaultValues` | שדה, פעולה: שינוי, מודל |
| `resolver, formState.errors, handleSubmit` | Rust - בדיקה וחזרה של שגיאות בשדות |
| `useFieldArray, setFocus` | קו מפתח יציב, ElementRef |

## הסבת התכונה

שדות התאמה עם שדה / Input וצורת מצב.הזיז מלוכלך / מלוטש, סינכרוני שגיאות מסונכרוניות וסיפק מפתחות מזהה מיתר לרשימה.

### רישום ושדות מנוהלים

Pass the same save callback. Both fields accept a positive decimal integer and enable Save only when the value is valid.

```tsx
import { useForm } from "react-hook-form";

export function Quantity({ save }: { save: (value: number) => void }) {
  const form = useForm<{ draft: string }>({ mode: "onChange", defaultValues: { draft: "" } });
  const valid = (draft: string) => /^\+?\d+$/.test(draft) && +draft > 0 && +draft <= 4_294_967_295;
  return <>
    <label>Quantity <input {...form.register("draft", { validate: valid })} /></label>
    <button disabled={!form.formState.isValid} onClick={form.handleSubmit(values => save(+values.draft))}>
      Save
    </button>
  </>;
}
```

`quantity_submit.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};
#[component]
fn quantity_form(cx: &mut Scope<'_>, save: impl Fn(u32)) -> Node {
    let draft = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let value = draft.get().parse::<u32>().ok().filter(|value| *value > 0);
    let submit = on_press(|_| value.into_iter().for_each(save));
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft.get()}/>
            <Button action={submit} label="Save" enabled={value.is_some()}/>
        </View>
    }
}
```

**בדיקת השינויים**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### כללים, נחישות וטעויות

שגיאות מסונכרנות, אימות מרחוק ותגובה להגיש.כאשר מסונכרן, בדוק את גרסת הטיוטה.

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

הפעל שתי בדיקות ברציפות, תשובה מיושנת לא צריכה לסמן ערך חדש.

[תיעוד הדוגמה](/he/components/form/)

### מערך שדה והתמקדות

בחר את זהות הקו שונה ממיקומה.אחסן את ערכו ואת שגיאותיו יחד עם המפתח, ליישם את המיקוד לאחר הבנייה.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**בדיקת השינויים**

להסיר את השורה הראשונה ולבדוק את השגיאות והתמקדו בהמשך.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

שלח ערכים ריקים, למחוק את השורה האמצעית של המערך, ובדוק תגובה מיושנת של הגשמה.

## במה FFCrate תומך

בקרה וסימנטיקה מוכנים.מנוע המעגל, שדות מקוננות ומיפוי שגיאות אוטומטי ידרוש קוד משלהם.

[תיעוד FFCrate](/he/components/form/) · [מקור ראשוני](https://react-hook-form.com/)
