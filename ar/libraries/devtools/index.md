# DevTools

افحص الشجرة المثبتة، وعدّل قيم Hooks المدعومة، وقِس الرسم والذاكرة ومعدّلات الاستدعاء لكل خيط.

المنصات - macOS · Windows :: الشبكة العالمية.

في بناء التصحيح، اختر عقدة مثبتة وافحص خانات Hooks وعدّل القيم المتاحة. يسجّل محلّل الأداء زمن تقييم المكوّنات وتغييرات الشجرة.

يحصي مخطّط كل خيط استدعاءات العرض أو حلقة الأحداث المكتملة في الثانية. للذاكرة وعدد الواجهات عدّادات مستقلة.

## البدء السريع

ملف تعريف Debug من جذور المستودع

```sh
FFCRATE_WEB_PROFILE=web-dev ./scripts/build-web-storybook.sh target/storybook-web-dev
./target/web-dev/ffcrate-web-storybook serve target/storybook-web-dev 127.0.0.1:4387
```

افتح Counter واضغط Inspect. اختر CounterView في Components وسجّل التغيير التالي في Profiler.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={9.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let next = on_press(|e| {
        count.update(e, |value| value.saturating_add(1))
    });
    let current = *count.get();
    use_debug_value(|| current.to_string());

    let row = |value| view! { <Text key={22} text={format!("Actions: {value}")}/> };
    let previous = Dom::new(&row(current.saturating_sub(1)));
    let patch = Dom::new(&row(current)).patches(&previous);
    view! {
        <Column gap={8.0}>
            {row(current)}
            <Button key={next} action={next} label="Update one node"/>
            <Text wrap={true} text={patch}/>
        </Column>
    }
}
```

## Rust API

### الاتصال والشجرة

- [`Application::devtools`](/api/rust/ffcrate/desktop/struct.Application.html#method.devtools) - يوصل المفتش إلى مضيف الأقراص.
- [`Inspector`](/api/rust/ffcrate/devtools/struct.Inspector.html) - Pictures of the tree, state and calculations.
- [`Scope::use_debug_value`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value) Name and value for the selected copy.

### التدفقات والقياسات

- [`ThreadMonitor::probe`](/api/rust/ffcrate/devtools/struct.ThreadMonitor.html#method.probe) - Registers the application-controlled stream.
- [`ThreadProbe`](/api/rust/ffcrate/devtools/struct.ThreadProbe.html) - Collects feedback from the flow cycle.
- ويجمع [`FrameCounter`](/api/rust/ffcrate/devtools/struct.FrameCounter.html) تواتر تنفيذ عمليات الإعادة.

## القيود

- يقيس لوحة الويب الطلبالسير الرئيسي لـ AnimationFrame وعاملون الويب المسجلين.في المضيف الأصلي، تظهر تدفقاتهم الخاصة بعد سؤال التسجيل.
