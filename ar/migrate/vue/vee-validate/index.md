# VeValidate ⁇ FFCrate

المكتبة؛ التغطية الجزئية

11,255 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/logaretm/vee-validate)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useField, defineField, validateOnBlur` | الميدان وحالة القذارة/المسدسة |
| `useForm, handleSubmit, useFieldArray` | نموذج Rust، مفاتيح ثابتة، أخطاء |

## انقل الوظيفة

تطابق في الميدان وفي الميدان بمفاتيح ثابتة وأخطاء في المسارات والقيم الأولية، واختيار النموذج القذر/الموش، وإرسال المعالج.

### قيمة الحقل والضبابية والتثبت

أبقوا النص والنوع الناتج منفصلين، وسجلوا قاعدة التحقق من اللحظة.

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

Enter the wrong value and check the reaction before and after the change of focus.

### المخطط والنتائج والقوائم

ربط أخطاء الخادم بالهوية الميدانية، بما في ذلك المجموعات المتكررة، القيام بفحص محلي قبل التقديم.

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

**التحقّق من التغييرات**

Remove the array element element and make sure that errors remain with the correct record.

[مرجع المثال](/ar/components/form/)

## تحقّق من النتيجة

إزالة العنصر الأوسط من المجموعة والتأكد من أن الاسم والخطأ والتركيز يعودان إلى الميدان الصحيح.

## ما يدعمه FFCrate

ويقوم نموذج التطبيق بفحص الدوائر والاستجابات غير المتجانسة.

[توثيق FFCrate](/ar/components/form/) · [المصدر الرئيسي](https://vee-validate.logaretm.com/)
