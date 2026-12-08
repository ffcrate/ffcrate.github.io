# مسارات التنفيذ والمهام

شغّل المهام على عمال خلفية مسمّين وأعد التقدّم أو النتيجة أو الإلغاء إلى المشهد.

المنصات - macOS · Windows :: الشبكة العالمية.

سجّل البرنامج في المضيف وشغّله من معالج. يستقبل المشهد التقدّم أو النتيجة في صورة إجراء.

ينفّذ مضيف سطح المكتب العمل الخلفي في خيوط أصلية. يشغّل Storybook للويب مهام Wasm في Web Worker. تعرض DevTools الحلقات المسجّلة.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في تحميل العمود، ابدأ اثنين من التدفقات. تحويل عناصر واجهة الاتصال حتى يأتي التقدم في المشهد.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={10.0}>
            <Text text={status} wrap={true}/>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let job = use_worklet(1);
    let progress = use_state(|| String::from("Ready to start"));
    let running = use_state(|| false);
    let start = on_press(|e| {
        running.set(e, true);
        progress.set(e, String::from("Starting…"));
        job.spawn(e);
        job.run(e, "4");
    });
    cx.on_worklet(&job, |e| {
        let kind = e.action.kind;
        if !e.action.value.is_empty() {
            progress.set(e, e.action.value.clone());
        }
        if kind != ActionKind::WorkletStarted && kind != ActionKind::WorkletProgress {
            running.set(e, false);
        }
    });
    let status = progress.get().as_str();

    view! {
        <Column gap={6.0}>
            <Button key={start} action={start} label="Count items in the background" enabled={!*running.get()}/>
            <Text text={status} wrap={true}/>
        </Column>
    }
}
```

## Rust API

### من جانب المشهد

- [`Scope::use_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet) Links the named stream to the component instance.
- [`Worklet`](/api/rust/ffcrate/hooks/struct.Worklet.html) إرسالات بدء، إلغاء ووقف الأوامر.
- [`WorkletCommand`](/api/rust/ffcrate/enum.WorkletCommand.html) - The command protocol between the stage and the host.
- وتستضيف عمليات [`Scope::on_worklet`](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet) أحداثا في سياق عنصر.

### وظائف المضيف والخلفية

- [`Application::worklet`](/api/rust/ffcrate/desktop/struct.Application.html#method.worklet) - يسجل المعالج مع هوية البرنامج.
- [`WorkletContext`](/api/rust/ffcrate/desktop/struct.WorkletContext.html) وهو يحيل التقدم ويقدم إشارة إلغاء.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) يعدل عمل المضيف الدوري المتعلق بالمعلومات الأساسية.

## القيود

- يجب على المعالج التحقق من إشارة الإلغاء وإكمال بين الأجزاء.تاريخ الويب يعمل برامجه في العاملين على الويب.
