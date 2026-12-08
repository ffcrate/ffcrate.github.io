# FFCrate

المعاطف الجزئية

14733 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/electron-userland/electron-builder)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | بطاقة تعريفية موقعة، أوتا |

## انقل الوظيفة

مُتطوّر، مُوقّع الهوية، البروتوكولات، الموارد، خطافات المُسلّح، التأهل الآلي، إجمع مع مُجمّعكم المحمول/الخطّي المباشر ونظام توقيعك.

### Installer and portable

مقارنة بالهيكلات، اتركي المستخدم طريقة واضحة للتركيب، اجمعي عناصر توقيع المنصة خارج وحدة التفتيش المشتركة.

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

تفقد الملفات خارج الخط و تشغيل على آلة نظيفة.

[مرجع المثال](/ar/libraries/pack/)

### التوقيع، والرقم القياسي للتطبيق، والتحديثات

وفر هوية المستجدات أو ينص على الانتقال من البيانات تحقق من النسخة/النسخة المتطابقة على القطعة الأثرية.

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

Install the previous build and update it with the same ID.

## تحقّق من النتيجة

تحقق من مجموعة المستودعات/المكتبات حيث يتم دعمها، أولاً، التركيب، التحديث، وإزالتها.

## ما يدعمه FFCrate

وصفات هدف إلكترون، لينكس، وخطاف الإنستيل غير مستوردة.

[توثيق FFCrate](/ar/libraries/pack/) · [المصدر الرئيسي](https://www.electron.build/)
