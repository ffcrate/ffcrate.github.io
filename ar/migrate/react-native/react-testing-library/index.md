# مكتبة اختبار الرد FFCrate

المكتبة؛ التغطية الجزئية

19,706 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/testing-library/react-testing-library)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate Harness, Accessible Role, Actions |
| `waitFor, findBy*, act` | Harness::tick, explicit states of Resource |

## انقل الوظيفة

إعادة كتابة الفحوصات حول الأسماء والأدوار المتاحة وإجراءات المستخدمين.

### البحث عن الأدوار والأحداث التي ينظمها المستخدمون

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[مرجع المثال](/ar/components/button/)

### التوقعات، والتنظيف، والفاخرة

تأكد من التوقعات والنتيجة والتنظيف دون أن يُرفق بتفاصيل الشجرة الداخلية

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**التحقّق من التغييرات**

بعد مغادرتك، لا تحتاج إلى تلقي نص جديد من الطلب المكتمل.

## تحقّق من النتيجة

Compare the initial focus, form submission, and error declaration on the same input data.

## ما يدعمه FFCrate

ولا تزال الاستفسارات التي قدمتها مكتبة الاختبار تنطبق على الصفحة الشبكية، أما بالنسبة لمضيفها الأصلي، فيستخدم شجرتها الرملية.

[توثيق FFCrate](/ar/api/#ffcrate-testkit) · [المصدر الرئيسي](https://testing-library.com/docs/react-testing-library/intro/)
