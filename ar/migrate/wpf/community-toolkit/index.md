# مفففام/ماوي ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

3777 GitHub ; CommunityToolkit.Mvvm stars at 2026-12-04. [مصدر المؤشر](https://github.com/CommunityToolkit/dotnet)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ObservableObject, RelayCommand` | خفض الطرازات وممكنة |
| `WeakReferenceMessenger, ObservableValidator` | الصورة والنطاق والتنظيف الصريح |

## انقل الوظيفة

اخترع "الملكة المُتبقية" و"الملكية المُلاحظة" و"السعاة" و"السلوك" و"المُنابر"

### الأجسام والأفرقة التي يمكن رصدها

إعبرْ المُتَولّدَ كما Rustيمكن أن ننكشف عن النموذج اتصلي بأوامر تحديد الهوية

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**التحقّق من التغييرات**

تفقد العمل قبل التغيير وبعده.

### Messenger, validation and DI

دمروا أحداث الحافلات و استمروا في التصويب ضعوا أخطاء الشكل بجانب الحقول و أعيدوا صياغتها عند التحرير

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**التحقّق من التغييرات**

إغلاق متلقي الحدث وتكرار النشرة.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من أمر (كانك) و إلغاء قيادة (آسينك) و اشتراكات دورة الحياة وحافظ على التركيز بعد الانتقال

## ما يدعمه FFCrate

المولدات ومجموعة أدوات السلوك الخاصة بشركة XAML لا تعمل داخل محطة Rust.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
