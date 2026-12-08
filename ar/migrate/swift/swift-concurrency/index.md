# Swift Concurrency ⁇ FFCrate

APIs and Standards Need a Adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Task, TaskGroup, @MainActor` | الفريق العامل |
| `AsyncStream, withTaskCancellationHandler` | التكوين المخزني والعملي |

## انقل الوظيفة

عزلة منشطين في المسابقة وإلغاء منظم مع مالكي المهام التابعين لمؤسسة Rust.

### المهمة، الرئيسية، والإلغاء

(ب) فصل حساب النتائج وتطبيقها - في المهمة، نقل البيانات المطلوبة، وقراءة النتائج في منطقة وحدة التفتيش المشتركة.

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

ألغي المجموعة عندما تغادر وتفتح نسخة جديدة

[مرجع المثال](/ar/libraries/hooks/#api)

### النتائج المتأخرة والأخيرة

تنظيم تدفق الصور وقاعدة الإنهاء، وجعل إلغاء النقل منفصلا عن تصفية الأحداث المتأخرة.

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

وبعد الإلغاء، لا يغير الرد حالة الشاشة الأخرى.

## تحقّق من النتيجة

تحقق من الإلغاء عند إغلاق الوالد، والطلبات المتزامنة، وعدم تحديث المعلومات الأساسية للموقع المدمر.

## ما يدعمه FFCrate

الممثلون وفرقة العمل سويفت لا يُنفذون في Rust- تحدد الحدود خصائص كل مهمة من المهام.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
