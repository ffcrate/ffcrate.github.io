# EAS Build / Submit / Workflows ⁇ FFCrate

التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `eas.json, Build Profiles` | ملف للشحن، مؤسسات البناء، التوقيع على النظام |
| `EAS Submit, Workflows` | فرق ffcrate-pack و CI |

## انقل الوظيفة

نقل المتغيرات والقطع الأثرية لكل ملف من بيانات eas.json إلى CI. Collect the release from Cargo, set the mobile host parameters in manifestos and sign with the platforms.

### الملامح والمعالين

نقل ملف البناء إلى مجموعة واضحة من البرامج/التوقيع/التوقيعات، وتتحقق المصنوعات اليدوية من التركيب بشكل منفصل بالنسبة للمضيف.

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

تحقق من الرزمة بالمنصة والنسخة المختارتين.

### مجموعات النواتج وسجلات التنفيذ

(ج) جمع رسوم السفر/السفر في خطوات منفصلة، والتوقيع وإرسالها إلى قناة المنبر، والتحقق من الموقع/الخط/المتنقل على آلة نظيفة.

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

Compare the size and composition of the artifacts and the installation without a network.

[مرجع المثال](/ar/libraries/pack/)

## تحقّق من النتيجة

تركيب القطعة الأثرية على آلة نظيفة، تحقق من الثانية بناء على القمة الأولى ومقارنة المحتويات خارج الخط/الخط/المتنقل.

## ما يدعمه FFCrate

وتتوفر أدوات التعبئة والملابس الداخلية، ويتم تكييف الخدمات الزراعية المتجمعة، وتغذية الأسهم، وتدفقات العمل الخاصة بالإفراج بصورة منفصلة.

[توثيق FFCrate](/ar/libraries/pack/) · [المصدر الرئيسي](https://docs.expo.dev/build/introduction/)
