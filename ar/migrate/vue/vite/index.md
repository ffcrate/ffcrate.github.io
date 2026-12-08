# Vite ⁇ FFCrate

Tool · Need an adapter

نجوم جيت هوب في 2026-1204 [مصدر المؤشر](https://github.com/vitejs/vite)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust / Wasm build, dev site, host formation |
| `base, publicDir, dist` | FFCrate Exports and Static Resource Tracks |

## انقل الوظيفة

(ب) توفير قاعدة اليورانيوم، والأساليب، والمتغيرات، واستراتيجية الأصول. Rust/Wasmابدأوا FFCrate :: نص التصدير، وترك الموقع الحالي للورقة المشتركة إلى أن يتم إنتاجه.

### بناء زبون، وتلفزيون ومحترف

نقل العملاء، والمتغيرات العامة، ونقطة الدخول على الشبكة بشكل منفصل. Rust/Wasm وطريقة الـ ديف الوطنية لديها خطواتها الخاصة لتحديث المعلومات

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

Run a local route with a relative API and proven origin.

[مرجع المثال](/ar/libraries/web/)

### الأصول والقاعدة والإفراج

تحقق من جذور الموقع وسياسة التأشيرة وضع الأصول العامة في التصدير أو نقلها صراحة إلى المجمع.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Open a deep URL, update the page, and comparison the loading of the font and picture.

[مرجع المثال](/ar/libraries/pack/)

## تحقّق من النتيجة

تحقق من البناء بدون (فايت) ، الموارد المُعادَلة ، استبدال المصدر الخاص ، ومفاتيح التلفزيون فقط

## ما يدعمه FFCrate

The Vite and JS HMR plug-ins only work on their own tree.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://vite.dev/guide/)
