# (العمل (مانجر FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Worker, WorkRequest, Constraints` | البلد المضيف وعامل العملية |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | الهوية المستدامة ونقاط التفتيش والتكرار |

## انقل الوظيفة

التركيز على وظيفة واحدة/مدة واحدة، وعلى الفريد، والقيود، وربط العمل بمهام مكتب خدمات الرقابة الداخلية، والتحميلات إلى ffcrate-transferاكرر بدون تأثيرات جانبية لمهمة دائمة

### التنفيذ والتخطيط

(ب) ترك التنفيذ مع القيود المفروضة على المنبر المدعوم، ونقل مهام العملية النشطة إلى البرنامج الملغي صراحة.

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

Compare the behavior when the network is disconnected and the process stopped.

[مرجع المثال](/ar/libraries/hooks/#api)

### المهام الفريدة والتكرار

(ج) كتابة سياسة الوكالة الأوروبية للطاقة الذرية/الحكومة المركزية والدولة الوسيطة، فيما يتعلق بمنظمة العفو الدولية، حفظ هوية العملية عند تكرارها.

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

Restart after partial processing and check for idempotence.

## تحقّق من النتيجة

تحقق من الشبكة، وقيود البطاريات، وتأخر بدء التشغيل والانتعاش بعد وفاة العملية.

## ما يدعمه FFCrate

تحتاج المعلومات المتعلقة بالتحديات والعمل الجدير بالملاحظة إلى مالك التطبيقات والتخزين.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://developer.android.com/develop/background-work/background-tasks/persistent)
