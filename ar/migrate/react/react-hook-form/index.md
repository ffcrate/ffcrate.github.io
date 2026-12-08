# React Hook Form ⁇ FFCrate

المكتبة؛ التغطية الجزئية

44,933 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/react-hook-form/react-hook-form)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `register, Controller, defaultValues` | ميداني، نموذج: تشانغ، |
| `resolver, formState.errors, handleSubmit` | Rust - checking and return of errors in the fields |
| `useFieldArray, setFocus` | Stable Key Line, ElementRef |

## انقل الوظيفة

الحقول المتطابقة مع الحقول/المدخلات وتشكيل الدولة حركوا الأخطاء القذرة/المرصنة والمتزامنة والمذهلة، وأعطوا مفاتيح الهوية للقائمة.

### التسجيل والمجالات المدارة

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

**التحقّق من التغييرات**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### القواعد والعزيمة والأخطاء

حل الأخطاء المتزامنة والتحقق عن بعد ورد الفعل الواجب تقديمها، وعند الإحباط، تحقق من مشروع النص.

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

أجري فحصين على التوالي، لا يجب أن يكون هناك إجابة قديمة.

[مرجع المثال](/ar/components/form/)

### الصفائف الميدانية والتركيز

اختر هوية الخط الذي يختلف عن موقفه، وخزن قيمته وأخطائه إلى جانب المفتاح، وتطبيق التركيز بعد البناء.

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

**التحقّق من التغييرات**

Remove the first line and check for subsequent errors and focus.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

إرسال القيم الفارغة، وحذف الصف الأوسط من الصفوف، والتحقق من الاستجابة المصادقة على المركب.

## ما يدعمه FFCrate

التحكمات والسيمانيات جاهزة ومحرك الدائرة والميادين المحورة ورسم الخرائط التلقائية للخطأ يتطلب رمزا خاصا بها

[توثيق FFCrate](/ar/components/form/) · [المصدر الرئيسي](https://react-hook-form.com/)
