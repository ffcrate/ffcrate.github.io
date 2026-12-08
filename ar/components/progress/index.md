# Progress

اعرض مقدار العمل المنجز أو أشر إلى استمرار العمل إذا كان المجموع مجهولًا.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/progress/) · [مثال على البناء](/playground/embed/components/progress/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, fraction: f32) -> Node {
    let id = cx.action("reading");
    view! { <Progress key={id} value={fraction} label="Reading the report"/> }
}
```

## مثال

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn progress(cx: &mut Scope<'_>) -> Node {
    let percent = use_state(|| 25_u32);
    let advance = on_press(|e| percent.update(e, |n| (n + 25).min(100)));
    view! {
        <Column gap={12.0}>
            <Progress key={18} value={*percent.get() as f32 / 100.0}
                      text={format!("{}%", percent.get())}/>
            <Button key={advance} action={advance} label="Added 25%"/>
        </Column>
    }
}
```

## الطرائق

- `value` (`f32`) - الأرقام النهائية تقتصر على النطاق 0... 1.
- `size` (`ProgressSize`) - ارتفاع 4 أو 8 أو 12 بيكس منطقي.
- `text / label` (`impl Into<String>`) - التوقيع المعقول والاسم المنفصل المتاح.
- `color / loading` (`ColorRole / bool`) - دور صب اللون والتعرية.

### حجم معروف

على سبيل المثال، 60 من 100 سجلات استخدام `value(0.6)`.في التوقيع تحدد ما هي العملية التي يتم تنفيذها.

### حجم غير معروف

الحفاظ على القيمة فارغة طالما أن الخادم يعد النتيجة والحد الأقصى غير معروف. `loading(true)` يضيف الشرائح في الجزء المملوء عندما يكون حصة معروفة بالفعل.

[Rust API](/api/rust/ffcrate/struct.Progress.html)
