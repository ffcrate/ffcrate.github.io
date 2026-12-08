# Tauri Shell / sidecars ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

634 828 نانوغرام @tauri-apps/plugin-shell downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Command.create, shell permissions` | القائمة المسموح بها بالطباعة والتحقق من الحمولة |
| `Child, stdout events, kill` | عدد محدود من الرسائل وتوقف |

## انقل الوظيفة

اختراع الأوامر وعربة الدراجة الأمامية واختيار كتيبات العمل لمهمات الطلب، وترك عملية منفصلة مع المضيف مع بروتوكول القيد الكاتب.

### القيادة والبارامترات التي يمكن التحقق منها

السماح بالعمليات بأن تُعطى أنواعاً وحججاً صريحة، وترك تنفيذ السيارة الجانبية لمكيِّف الطلب المحلي.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

أرسل طريقة غير مألوفة وقيمة من النوع الخطأ

### تدفق الانسحاب، إلغاء وتوقيت الحياة

ربط العملية بالعملية والمالك، تحد بشكل منفصل من حجم الناتج وطريقة الإكمال عندما تغلق النافذة.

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

أغلقي النافذة أثناء عملية نشطة وتأكدي من عدم التحديث في وقت متأخر

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من إغلاق السيارات الجانبية، وتوقيت التوقف، وإعادة البدء، ورفض الحجج غير المتوقعة.

## ما يدعمه FFCrate

ولا توجد قيادة مشتركة للسيارات من طراز API، كما لا يوجد تسليم للسيارات الجانبية متوافق مع تاوري في محطة FFCrate.

[توثيق FFCrate](/ar/libraries/worklets/) · [المصدر الرئيسي](https://v2.tauri.app/plugin/shell/)
