# React Native Worklets ⁇ FFCrate

المكتبة؛ التغطية الجزئية

:: 926 081 14 نانوغراماً مربعاً؛ تنزيلات من الزملاء المتفاعلين من 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | البرنامج والعمل المسجل |
| `scheduleOnRN, runtime lifecycle` | العمليات المتعلقة بالعمل والهوية |

## انقل الوظيفة

إعادة كتابة هيئة العمل إلى وظيفة محددة ببيانات مملوكة للتدفقات، وإرسال الرسائل المستنسخة وتحديد حدث الإلغاء والإغلاق وإنهاء الخدمة بصورة منفصلة.

### الرسوم والعمال والحمولات

إعادة كتابة الحساب كوظيفة على القيم المحولة، ويحدد تحديد البرنامج في التسجيل المضيف.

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

Run from two copies and check that the events correspond to the desired key.

[مرجع المثال](/ar/libraries/hooks/#api)

### الإنجاز والتقدم والإلغاء

التقدم المحرز/النجاحات/الفشل/الإلغاء، وبعد إغلاق الشاشة، ترفض الردود المتأخرة على بطاقة الهوية.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

Create a second run and deliver the first result last.

## تحقّق من النتيجة

ألغي المهمة الطويلة، أغلقي الشاشة قبل الإجابة، وتأكدي من أن الركض التالي يستخدم مُحدّد جديد.

## ما يدعمه FFCrate

وتتوقف مجموعة المجرى والقيم المشتركة على الجهة المضيفة. ولا تستورد المواد المسروقة.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://docs.swmansion.com/react-native-worklets/)
