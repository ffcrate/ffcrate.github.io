# FFCrate

הספרייה צריכה מתאם

44,601 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/colinhacks/zod)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, מ-Str ותוצאה |
| `discriminatedUnion, refine, optional` | Rust enum, Option, Domain Verification |

## הסבת התכונה

שמור את הכללים parse / בטוחParse, הזיכוכים, ואת ההמרות של כניסה. Express DTOs כמו Rust סוגים, להחזיר את הנתיב שגיאה לשדה מסוים, ולשמור בדיקות אסימונים בנפרד מ parse.

### ניתוח וטרנספורמציה

לתאר באופן אקספונציאלי את המרה הקו-טיפוס, שדות חובה, ומגבלות. לאסוף שגיאות עם הדרך לשדה בגבולות הטופס.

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

לבדוק את הקלט הריק, 0, טקסט וערך שניתן לאפשרי.

### אפשרויות, זיכוך ואפסים

להרכיב את הדיספליטור ואת כל אפשרות. Distinguish בין החסר לבין הערך הריק לפני הנורמליזציה, אם API צריך את זה.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**בדיקת השינויים**

מהשכר הישן אתה מקבל את אותו הערך, לדחות את האפשרות הלא ידועה.

## בדקו את התוצאה

השתמש באותם תיקונים חוקיים ולא חוקיים של JSON, כולל שדות לא ידועים, איחוד וגבולות מספריים.

## במה FFCrate תומך

FFCrate אינו כולל מנוע מעגלים משותף או דור סכימה מזואד.

[תיעוד FFCrate](/he/components/form/) · [מקור ראשוני](https://zod.dev/)
