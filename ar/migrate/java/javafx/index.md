# JavaFX / OpenJFX ⁇ FFCrate

UI-tulkit · Partial coating

315 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/openjdk/jfx)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | العمل والتقدم |

## انقل الوظيفة

تحويل متحكم من طراز FXML إلى Scene، والممتلكات/الملزمة إلى قيم ومناسبات قابلة للحساب، ملاحظ إلى صفات رئيسية.

### FXML, binding and control

Extract the state from the FXML controller. Mandatory properties and child content are transmitted to the screen function.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**التحقّق من التغييرات**

تحقق من الوضع بدون عنصر الطفل والنسخة الكاملة.

### UI Flow and Asynchronous Task

فالحسابات غير مكتملة، ويطبق التقدم والنتيجة على مجهز وحدة التفتيش المشتركة، ويعود الإلغاء إلى حالة العملية.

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

تحقق من الدخول خلال عملية جراحية حادة والنافذة تغلق

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من مالك التركيز الأصلي، حساب الحجم، وطريقة المرحلة، وأمر حرر الحدث.

## ما يدعمه FFCrate

ولا يشمل الرسم البياني لموقع FXML وJvaFX في FFCrate.

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://openjfx.io/openjfx-docs/)
