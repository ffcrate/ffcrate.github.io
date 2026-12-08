# أداة التحزيم

احزم التطبيق كأرشيف محمول أو مثبّت صغير عبر الشبكة أو مثبّت كامل دون اتصال.

منابر - macOS Windows

يضمّ الأرشيف المحمول التطبيق وموارده. ينزّل المثبّت عبر الشبكة الحزمة الموقّعة، ويأتي المثبّت دون اتصال بالحزمة داخله.

تعرض واجهة التثبيت المصدر المحدّد والتنزيل والتحقّق والتثبيت. أضف نص الترخيص إذا تطلّبته الحزمة.

## البدء السريع

من جذور المخازن

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

يظهر التقرير أهداف التجميع، وتنسيقات التسليم، ومعايير التوقيع.المثال أدناه يجمع المحمول دون شبكة.

## JSX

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

## Usage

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
            <Button key={change} action={change} label={name}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Rust API

### أشكال

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) Online تنزيل الرزمة المعدة، خارج الخط يحتويه داخل.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) Configuration of installer, mirrors and signatures.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) - Disassembles the composition from the contents of the package.

### إعداد المنشأة

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) - Reads the optional text of the license.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) يفحص حزمة البناء قبل التركيب.

## القيود

- وتستخدم توقيع الحزم الأصلية أدوات macOS أو Windows.يتم جمع المحمول دون وضع المؤشر على الخادم.
