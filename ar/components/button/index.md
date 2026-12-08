# Button

ابدأ إجراء بزر نصي أو أيقونة واعرض حالة التحميل حتى ينتهي.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/button/) · [مثال على البناء](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## مثال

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

## الطرائق

- `new` (`(u64, u64, impl Into<String>)`) - The blue key, Press action ID and visible text.
- `variant` (`ButtonVariant`) - لون ووزن بصري للعمل.
- `size / shape` (`ButtonSize / ButtonShape`) - الكثافة والشكل، كما أن الزنابق والمسار متاحان.
- `enabled / loading` (`bool / bool`) - توافرها وريثما يتم إنجازها.
- `selected` (`bool`) - القيمة الحالية للقيادة المبدلة.
- `leading / trailing` (`Node`) - The icon before or after the signature.
- `touch_target` (`bool`) - يزيد الحد الأدنى من المساحة الملحة.
- `align_content` (`Align`) - الموقف الأفقي للنص والرمز داخل الزر.

### الأنماط

استخدم `Primary` للإجراء الرئيسي، و`Secondary` أو `Outline` للأزرار المجاورة، و`Ghost` لإجراء أقل بروزًا، و`Danger` للحذف. تستمد الأنماط ألوانها من المظهر الحالي.

### الحجم والإدخال باللمس

تتوفّر أحجام من `Xs` إلى `Xl` بارتفاعات ٢٢ و٢٦ و٣٢ و٣٨ و٤٤ بكسل منطقيًا. توسّع `touch_target` مساحة اللمس إلى ٤٨. لزر بعرض كامل استخدم Column ممدّدًا. لتحديد عرض ثابت، اضبط `width` على Button.

### الحالات

يبقي `loading(true)` النص ظاهرًا ويمنع تكرار الإجراء إلى أن تكتمل العملية. يعطّل `enabled(false)` الإجراء ويخفّف مظهر الزر. مرّر حالة الإجراء القابل للتبديل عبر `selected`.

### الأيقونات ولوحة المفاتيح

يضع `leading` الأيقونة قبل النص، ويضعها `trailing` بعده. لزر بلا نص ظاهر، مرّر `icon={<Icon …/>}` واضبط اسمًا يقرأه قارئ الشاشة في `label`. في الويب والتطبيقات الأصلية، يمكن تفعيل الزر بمفتاح Enter أو مفتاح المسافة.

[Rust API](/api/rust/ffcrate/struct.Button.html)
