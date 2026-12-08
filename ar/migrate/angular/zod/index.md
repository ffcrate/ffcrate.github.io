# Zod ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

44,601 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/colinhacks/zod)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `z.object, coerce, safeParse` | DTO, FromStr and Result |
| `discriminatedUnion, refine, optional` | Rust enum, Option, Domain Verification |

## انقل الوظيفة

وفّر قواعد الطرد/المحافظة، والصقلات، وتحويلات قطع الأشجار. Rust ارجع مسار الخطأ الى حقل معين وابقي شيكات اسينك منفصلة عن الطرد

### التحليلات والتحولات المواضيعية

يرجى وصف التحويل من خط إلى نوع، والحقول الإلزامية، والقيود، وجمع الأخطاء مع المسار إلى الميدان عند الحدود الشكلية.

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

**التحقّق من التغييرات**

تحقق من المدخلات الفارغة، صفر، نص وقيمة مسموح بها.

### الخيارات والصقلات والإبطالات

فك التشريح بين المفرق وكل خيار، والتفريق بين القيمة المفقودة والقيمة الفارغة قبل التطبيع، إذا كان الـ (API) بحاجة إليها.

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

**التحقّق من التغييرات**

من الحمولة القديمة تحصل على نفس القيمة، رفض الخيار المجهول.

## تحقّق من النتيجة

Use the same valid and invalid JSON fixtures, including unknown fields, union, and numerical boundaries.

## ما يدعمه FFCrate

ولا تشمل محطة FFCrate محركاً مشتركاً أو جيلاً من المواد الكيميائية من زود.

[توثيق FFCrate](/ar/components/form/) · [المصدر الرئيسي](https://zod.dev/)
