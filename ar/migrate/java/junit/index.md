# JUnit ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

065 7 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/junit-team/junit-framework)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | مجموعة الاختبارات للمرحلة، تشغيل مستقل للمضيف |

## انقل الوظيفة

نقل طاولات البارامترات والتجهيزات إلى Rustأترك اختبارات العقد لكلا التنفيذين على حافة القديم API.

### التثبيتات والتأكيدات والمواصفات

:: تحويل المدخلات والتوقعات، وتحديد الدولة في بداية كل اختبار، وتحصل حالات Rust على جدول قيم أو اختبارات فردية.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

Compare the coverage of a successful transition and deviation.

### التكامل والنظام الحدودي

انقذوا اختبارات خدمة جافا بجانب الخادم FFCrateتحقق من الشعارات و الحدث ثم تؤكد الـ "إس"

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Do one run with a real focus and one without a platform window.

[مرجع المثال](/ar/components/button/)

## تحقّق من النتيجة

تشغيل مجموعة قديمة/جديدة بنفس البيانات، والتحقق من التمزق والعزلة العامة للدولة.

## ما يدعمه FFCrate

ولا تستخدم تمديدات اختبارات الآلية المشتركة وإمكانية الوصول إلى المعارف الجديدة إلا في الوحدات السابقة.

[توثيق FFCrate](/ar/api/#ffcrate-testkit) · [المصدر الرئيسي](https://docs.junit.org/current/user-guide/)
