# FFCrate

צורך מתאם

101,704 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/microsoft/playwright)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `getByRole, click, expect` | Node Semantics, תפקידים ואירועים |
| `test fixtures, page.goto, context.setOffline` | פורסם Web-artifact ו Testkit |

## הסבת התכונה

השאירו את בדיקות הדפדפן בקצה של אתר האינטרנט פריטים.שנה את המאתרים לתפקיד FFCrate / חתימה וחזרו על מבחן ההילוכה מראש/פוסט.עבור סצינות Native, השתמש ב- FFCrate Testkit ורץ על מכשירים.

### אירועים ואירועים לאחר ההיחלשות

השאירו את המשחק במילוי תפקידים יציבים ושמות זמינים יקלו לחזור על הבדיקה לאחר שינוי העץ.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**בדיקת השינויים**

מצא את הכפתור על ידי תפקיד ושם ומאשר את השינוי בטקסט.

[תיעוד הדוגמה](/he/components/button/)

### SSR, Back and Offline

שמור E2E עבור המארח הדפדפן, תסריטים מקומיים לרוץ Testkit.השוואה HTML לפני הורדת Wasm ולאחר האירוע הראשון.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**בדיקת השינויים**

פתח את הנתיב הישיר ולחץ על חזרה ביישום קבוע ומותקן לא מקוון.

[תיעוד הדוגמה](/he/libraries/web/)

## בדקו את התוצאה

הפעל קישורים ישירים, בחזרה, SSR, לא מקוון, מקלדת וצילומי מסך על מנועי שונים.

## במה FFCrate תומך

Playwright מתאים ככלי פיתוח.חבילות יישומים אינן תלויות בו.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://playwright.dev/docs/intro)
