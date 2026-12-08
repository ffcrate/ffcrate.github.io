# Playwright ⁇ FFCrate

Tool · Need an adapter

101,704 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/microsoft/playwright)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `getByRole, click, expect` | النواة والأدوار والمناسبات |
| `test fixtures, page.goto, context.setOffline` | نُشرت على شبكة الإنترنت |

## انقل الوظيفة

اترك اختبارات المصفوفين عند حافة القطعة الأثرية على الشبكة العالمية، غير أجهزة تحديد المواقع إلى الدور/التوقيع FFCrate، وكرر اختبار التهوية قبل/البعد، و بالنسبة للمشاهد الأصلية، استخدموا مجموعة الاختبارات الخاصة بـ FFCrate وشغلوا الأجهزة.

### مواقع ومناسبات بعد الهضبة

دع (بلارايت) في (ديفير)، الأدوار المستقرة والأسماء المتاحة ستسهل إعادة الاختبار بعد تغيير الشجرة.

`button.rs`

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

**التحقّق من التغييرات**

Find the blue by role and name and confirm the change in text.

[مرجع المثال](/ar/components/button/)

### SSR, Back and Offline

وفّر (إي تو إي) لمضيف المصفوفين، وتدير النصوص الأصلية (الاختبار)، وقارن (HTML) قبل تحميل (Wasm) وبعد الحدث الأول.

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

**التحقّق من التغييرات**

افتح الطريق المباشر و اضغط مرة أخرى في التطبيق العادي والمركّب خارج الخط.

[مرجع المثال](/ar/libraries/web/)

## تحقّق من النتيجة

تشغيل وصلات مباشرة، العودة، SSR، خارج الخط، لوحة مفاتيح وشاشات على مختلف المحركات.

## ما يدعمه FFCrate

(بلايرايت) مناسبة كأداة إنمائية، ولا تعتمد مجموعات التطبيقات على ذلك.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://playwright.dev/docs/intro)
