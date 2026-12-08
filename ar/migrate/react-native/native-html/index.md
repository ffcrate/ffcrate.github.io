# React Native Render HTML ⁇ FFCrate

المكتبة؛ التغطية الجزئية

3653 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/meliorence/react-native-render-html)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html and link policy |
| `custom HTMLElementModel, renderers, images` | أثاث وصور وأجهزة انتقاء |

## انقل الوظيفة

(ب) مصادر منفصلة لشبكة HTML، وسماحها بالسموم، ووصلاتها، وأجهزة إصدارها حسب الأعراف، ودعمت حركة HTML من خلال ffcrate-html.

### HTML and secure links

ضع جانباً مجموعة فرعية من العلامات ومكيفاً للوصلات الخارجية، وتؤدي أساليب السحب الآلي إلى إلقاء نظرة مدعمة مع الاستضافة في الاعتبار.

`rich_editor.rs`

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

**التحقّق من التغييرات**

تحقق من العنوان والقائمة ومناولة بند غير معروف

[مرجع المثال](/ar/components/rich-editor/)

### صور البناء والتجهيزات العرفية

اختاروا مورد الصور من الملصق وضبط حجمه وتناسبه، ووصفوا السائل المسيّل و التراجع.

`image.rs`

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

**التحقّق من التغييرات**

تحقق من الموارد غير المتاحة والنص الطويل حول الصورة.

[مرجع المثال](/ar/components/image/)

## تحقّق من النتيجة

تحقق من النصوص الطويلة، والقوائم، وتجهيز الرابط، والخصائص غير المتوقعة، و RTL.

## ما يدعمه FFCrate

The browser CSS model and custom renderers React Native registration are not automatically recreated.

[توثيق FFCrate](/ar/api/#ffcrate-html) · [المصدر الرئيسي](https://meliorence.github.io/react-native-render-html/)
