# Image

لائم الصورة مع إطارها واختر الجزء الظاهر منها.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/image/) · [مثال على البناء](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## مثال

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

## الطرائق

- `src` (`impl Into<String>`) - الطريق إلى الصورة.
- `fit` (`ImageFit`) - قاعدة تناسب الحجم المخصص.
- `width / height` (`f32`) - الحدود التي ترسم فيها الصورة.

### تسجيل الدخول أو ملء

مقارنة `Contain` و `Cover` في المثال التفاعلية.الأول يظهر الصورة بأكملها.الآخر يملأ المنطقة والنباتات إذا لزم الأمر. `Stretch` يقيس العرض والارتفاع بشكل مستقل.

### الموارد والنص البديل

مرّر مسارًا إلى مورد يمكن للمضيف الوصول إليه. أضف `accessible_name` للصورة ذات المعنى كي يحصل DOM على قيمة alt. يحدّد `InlineImage::crop` الجزء المرئي من الصورة المضمّنة.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
