# FFCrate

المكتبة: تحتاج إلى مكيّف

317 6 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/rust-windowing/winit)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | الطلب، ويندو سبيك، الأفرقة |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | الأحداث وViewportSnapshot وطلب التحديث |

## انقل الوظيفة

(أكتبوا أحداث (ويندوفت) و حلقة التظاهر والأنواع النوافذية للنظم (ترجمة المنظر و المرشد والمفاتيح و دورة الحياة إلى (التطبيق/المشهد

### حلقة الأحداث وخصائص النوافذ

وضع مالك واحد للدورة وترجمة النوافذ بالاسم والطريقة، إذا تم إنقاذ النسيج، اخترق المشهد عبر الحدود المضيفة.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**التحقّق من التغييرات**

Create two windows and close one without endinging the other.

[مرجع المثال](/ar/libraries/desktop/)

### الأحداث، وعامل الجدول، والتركيز

إعادة الربط، وإدارة شؤون الإعلام، والتوجه نحو طلقة واحدة، وطلب إعادة سحب الرطبة بعد تغيير النموذج أو استضافة الهندسة.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**التحقّق من التغييرات**

حرّك النافذة إلى شاشة أخرى وتحقق من النص والاختبار

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحققوا من قرب/معلق/العطر، وإدارة شؤون الإعلام، والوحة، ومدخلات وزائرات المشاريع الصغيرة والمتوسطة الحجم في كل مكتب من عمليات حفظ السلام.

## ما يدعمه FFCrate

Own FFCrate المضيفون لديهم مصفوفة أضيق من البرامج.

[توثيق FFCrate](/ar/libraries/desktop/) · [المصدر الرئيسي](https://docs.rs/winit/latest/winit/)
