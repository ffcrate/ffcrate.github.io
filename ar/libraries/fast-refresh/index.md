# Fast Refresh

أعد تحميل مشهد Rust متوافق أثناء التطوير مع إبقاء حالة المضيف الأصلي.

منابر - macOS Windows

يراقب مضيف التطوير حزمة المشهد ويعيد بناءها تدريجيًا، ثم يحمّل الوحدة الجديدة بعد التحقّق من ABI.

عند تعديل واجهة أو معالج، أبقِ المفاتيح وأنواع الحالة متوافقة. إذا تغيّر المضيف أو ABI المشهد، فأعد بناء المضيف.

## البدء السريع

macOS أو Windows · ملف تعريف Debug

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في المضيف الأصلي، اترك النص في الحقل ثم تغيير التوقيع إلى معرض/المسرح.

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! { <Column gap={8.0}>
        <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
        <Button key={replace} action={replace} label="Switch view version"/>
    </Column> }
}
```

## Rust API

### المضيف والاتصال

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) يسجل المسارات التي يتعين اتباعها أثناء التنمية.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) - يستعاض عن تنفيذ الموقع بتجمع متوافق جاهز الصنع.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) - Exports the input point of the replacement module.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) - أعطى المضيف فرصة لقبول تحديث المشهد.

## القيود

- بعد تغيير ABI، يجب إعادة تجميع أنواع المضيف أو المضيف الموارد الأصلية.يتم تحميل الآثار المحلية وتسجيلها مرة أخرى بعد استبدال المشهد بنجاح.
