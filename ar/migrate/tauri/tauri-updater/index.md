# Tauri Updater ⁇ FFCrate

المكتبة؛ التغطية الجزئية

1,521,216 downloads of npm ; @tauri-apps/plugin-updater for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota, mirrors and signed package |
| `check, downloadAndInstall` | إعداد الإصدارات وتركيبها واستعادة |

## انقل الوظيفة

نقل المفتاح العام، وقنوات الإطلاق، وسياسة النسخ، والتوافر التقريبي إلى مؤشر موقّع على FFCrate، واستخدام سلسلة منفصلة للمنحرف الأول من تاوري إلى مجموعة جديدة.

### البيانات الوصفية، واليوران، والتحقق

وشكل مؤشراً جديداً ومفتاحاً للقناة المختارة، يجب أن يطابق اسم النسخة والمنصة الأثرية المتاحة.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

تحقق من الاختيار بين مرأتين وتوقيع سيء

[مرجع المثال](/ar/libraries/ota/)

### التركيب والتقدم والتراجع

سياسات التراجع والتحولات الكيميائيّة بمعزل عن تحميل الحزمة، أظهر خطأً إن لم تستطع تطبيق النسخة الجديدة.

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

توقف في منتصف التحميل وتحقق من فتح النسخة القديمة

## تحقّق من النتيجة

القيام بالتحديث الطبيعي، وفشل الإشارة، وخطأ الشبكة، وتراجع عند إعادة التشغيل.

## ما يدعمه FFCrate

مخططات المناشف والتوقيع مختلفة، يتطلب تحديث لينكس مضيفا قائما.

[توثيق FFCrate](/ar/libraries/ota/) · [المصدر الرئيسي](https://v2.tauri.app/plugin/updater/)
