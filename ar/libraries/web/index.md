# مضيف الويب

ارسم HTML دلاليًا، وعالج الإدخال في جلسة Rust/Wasm، وأتح المسارات العامة دون اتصال.

المنهاجات - الشبكة العالمية.

يولّد Rust ‏HTML الأولي ويحسب تغييرات DOM من الإجراءات اللاحقة. عند إعادة الربط يستخدم المتصفح DOM الموجود ويحافظ على مفاتيح العقد المطابقة.

يتضمّن التصدير الثابت HTML للمسارات وWasm وبيان تطبيق ويب وService Worker. افتح Storybook للويب لترى التصدير يعمل.

## البدء السريع

Rust wasm32-unknown-unknown · من مستودع الجذر

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

افتح /counter/ على localhost:4387.الصفحة تعطي HTML وربط Rust/Wasm لمعالجة النقرات.

## JSX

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

## Usage

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={8.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            <Text wrap={true} text={html}/>
        </Column>
    }
}
```

## Rust API

### راندر و باتشي

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) -إنه يبني "إتش تي إل" من الخشب
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) Calculates changes relative to the previous DOM.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) - يلتقط الخادم بجانب HTML على العميل.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) يغير الطريق النشط في الدورة.

### HTML و الصادرات

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html) أشكال(أ) Storybook قذيفة الدورة لمسار معين
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html) تُدرج طرق التصدير الثابت.

## القيود

- يتطلب موظفو الخدمة HTTPS أو التراجع.يتضمن الصادرات الإحصائية مسبقاً طرق معروفة.للمعايير الخادم، قم بتشغيل خادم مدمج Storybook أو قم بتوصيل خادم التطبيق الخاص بك.
