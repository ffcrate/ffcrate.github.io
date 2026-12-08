# תגית: FFCrate

צורך מתאם

84,356 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/vitejs/vite)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust / Wasm בונה, אתר dev, תצורה מארחת |
| `base, publicDir, dist` | FFCrate יצוא ו-Static Resource Tracks |

## הסבת התכונה

שמור את בסיס ה-URL, כינויים, משתנים ואסטרטגיה לנכסים.עבור Rust / Wasm, להתחיל עם תסריט יצוא FFCrate ולהשאיר את Vite הקיים עבור חלק JS עד שהוא פלט.

### בנה לקוח, env ו- Proxy

הזיזו פרוקסים, משתנים ציבוריים, ונקודת הכניסה לאינטרנט בנפרד. Rust / Wasm ו- Native dev יש את צעדי העדכון שלהם.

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

רוץ בנתיב מקומי עם קרוב משפחה API מקור מוכח.

[תיעוד הדוגמה](/he/libraries/web/)

### נכסים, בסיס ושחרור

בדוק את שורש האתר ואת מדיניות הגרד.שים את הנכסים הציבוריים בייצוא או להעביר במפורש לאספן.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**בדיקת השינויים**

פתח כתובת URL עמוקה, לעדכן את הדף, ולהשוות את ההטענה של הגופן והתמונה.

[תיעוד הדוגמה](/he/libraries/pack/)

## בדקו את התוצאה

בדוק לבנות ללא Vite, כתובת אתר משאבים, מקור SSR substitution, ו unable dev-Only env מפתחות.

## במה FFCrate תומך

ה-Vite ו-JS HMR Plug-ins פועלות רק על העץ שלהם.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://vite.dev/guide/)
