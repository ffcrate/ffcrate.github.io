# آخر حرف /إدماج آخر FFCrate

المعاطف الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate Harness, Tick, Tap and Semantics |
| `integration_test, golden, Semantics` | Storybook, Testkit and Real Hosts |

## انقل الوظيفة

(ب) جمع المشهد والثدييات في التكتيكيت، وتحديد الوقت المحدد للزمن والاختبارات الخاصة بالطوارئ/الطوارئ، وفحص أسطح النظام واللوحات الرئيسية والإخطارات على المحاكاة أو الأجهزة.

### الإغراق والمس

اصنع مشهداً به تركيبة ووقت ثابت ابحث عن العنصر عن دوره واسمه وانقله إلى مضيف الاختبار المعتاد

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

وبعد الضغط، ينبغي أن يتغير النص المتاح للزر.

[مرجع المثال](/ar/components/button/)

### الملاحة والصور والثدييات

تحقق سيناريو واحد على رأسها، ثم تؤكد تركيزها الأصلي وعودتها إلى الجهاز، من أجل أطر الذهب، و أحجام الصيد وموضوعها.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**التحقّق من التغييرات**

تحقق من العودة إلى المشروع وقرأها قارئ الشاشة

[مرجع المثال](/ar/libraries/routing/)

## تحقّق من النتيجة

اجري الاختبار عن طريق الصنبور/النواتج/السجلات ومقارنة الصور بنفس أحجامها وعلاماتها ومنصاتها.

## ما يدعمه FFCrate

(غولدن فلاتر) لا يتطابق مع أي صانع آخر FFCrate المعيار المرجعي

[توثيق FFCrate](/ar/api/#ffcrate-testkit) · [المصدر الرئيسي](https://docs.flutter.dev/testing)
