# Expo Updates / EAS Update ⁇ FFCrate

المكتبة؛ التغطية الجزئية

:: 952 826 7 نانوغرام من المليونات؛ تنزيلات زائدة من 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `updates.url, runtimeVersion, channel` | الرزمة الموقّعة والفهرسة والتوافق |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | قناة التحقق من الإطلاقات والتسليم |

## انقل الوظيفة

انشر حزمة سطح المكتب الموقّعة وفهرسها لـ macOS وWindows. استخدم قناة التوزيع المدعومة لبناء الهاتف الأصلي.

### القنوات والنسخ والفهرسة

وبالنسبة لكل مضيف، يحدد نسخة من الطرد والمرآة، ويخزن بشكل منفصل عقد البيانات الذي يجري تحديثه.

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

ضع مرآة غير متاحة وتوقيع شخص آخر

[مرجع المثال](/ar/libraries/ota/)

### النشر والتركيب والتجدد

افصلوا حزمة الحواسيب المكتبية والإفراج المتحرك أعدوا نسخة وقطعة أثرية واستعادة وفحص الدائرة على التراجع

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

Returning to the previous release must open the previously created data.

## تحقّق من النتيجة

ثبّت إصدارًا أقدم. أوقف مرآة، وتحقّق من رفض التوقيع الخاطئ ومن بقاء التطبيق القديم والبيانات صالحَين بعد فشل التثبيت.

## ما يدعمه FFCrate

يختار EAS Update تحديثًا متوافقًا مع إصدار بيئة التشغيل. يثبّت OTA في FFCrate حزمة سطح مكتب موقّعة. حدّد سياسة التوزيع بحسب إصدارات الحزم.

[توثيق FFCrate](/ar/libraries/ota/) · [المصدر الرئيسي](https://docs.expo.dev/eas-update/introduction/)
