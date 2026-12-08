# Swift Package Manager ⁇ FFCrate

Tool · Need an adapter

10,258 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/swiftlang/swift-package-manager)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Package.swift, targets, products` | طرود البضائع وملامحها وملامحها |
| `binaryTarget, resources, swift build` | ffcrate-pack and verifiable release |

## انقل الوظيفة

(أ) الأهداف المنفصلة لـ (سويفت) والموارد وأعلام المنصات - توضع نماذج مشتركة لـ (Rust) في حيز عمل كارغو، ويترك صاحب الاستحقاقات مضيف (سويفت) ويبني أهدافه المتعلقة بالرمز Xcode.

### الأهداف والمنتجات والسمات

لكل غرض، يقرر ما إذا كان مضيف سويفت الأصلي سيبقى أو ينتقل إلى Rust- نقل نطاق الموارد ونوع الناتج الأثري.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**التحقّق من التغييرات**

تحقق من مجموعة الأهداف، ونسخ الموارد وتوافرها.

### القطع الأثرية والتوقيع

وينبغي أن تصدر منظمة العفو الدولية دفتر كارغو ثنائياً، وإذا لزم الأمر، قذيفة منبرية، وأن تحتفظ بتوقيع ونسخة الطلب في ملفات النواتج.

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

تحقق تركيبة نظيفة من قطعة أثرية جديدة.

[مرجع المثال](/ar/libraries/pack/)

## تحقّق من النتيجة

تحقق من محفوظات (إكسيد) مع البنية الصحيحة، والشخصيات، ورقم البناء، ومسارات الموارد.

## ما يدعمه FFCrate

عبوات سويفت متصله بزوارع المشروع المضيف لا يوجد تبعيات خارجية في الرسم البياني لإطلاقات FFCrate

[توثيق FFCrate](/ar/guides/project-structure/) · [المصدر الرئيسي](https://www.swift.org/package-manager/)
