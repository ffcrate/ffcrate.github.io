# Expo TaskManager / BackgroundTask ⁇ FFCrate

المكتبة؛ التغطية الجزئية

3134,578 npm ; expo-task-manager downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | تسجيل العمال والمضيفين |
| `task payload, unregisterTaskAsync` | سجل المعاملات |

## انقل الوظيفة

تحديد أنواع المهام والسجل في بداية العملية، واستخدام نظام التشغيل الموحد للعمل الدوري، والتحميل عند التعليق - نظام تبادل الوثائق الرسمية - ffcrate-transfer - لمهام العمليات - كتيبات.

### التسجيل والتنفيذ

(ج) حساب سجل العمليات في إطار بطاقة الهوية، الجداول الزمنية للإنذار الدوري وفقاً لقواعد محدودة، باستثناء ما يتعلق بمكيِّف المنبر.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**التحقّق من التغييرات**

Distinguish between process pause, screen closure and application termination.

[مرجع المثال](/ar/libraries/hooks/#api)

### البيانات المؤجلة والاسترداد

اكتب النسخة، الهوية، نقطة التفتيش للمهمة قبل الانتقال إلى مكتب خدمات الرقابة الداخلية، وعند إعادة تشغيل السجلات الحالية فقط.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**التحقّق من التغييرات**

Restart during the operation and make sure there is no double recording.

## تحقّق من النتيجة

تحقق من إعادة التشغيل أو الإلغاء أو إعادة التشغيل أو إعادة التشغيل، وبداية الخلفية وإلغاء جهاز حقيقي.

## ما يدعمه FFCrate

ويتخذ مجلس الأمن القرار بالبدء، ولا يوجد ضمان عالمي للفصل أو العمل بعد الإنهاء القسري.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/background-task/)
