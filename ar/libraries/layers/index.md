# الطبقات العائمة

اربط نافذة منبثقة أو تلميحًا بعنصر، أو افتح حوارًا مشروطًا، أو انقل محتوى مثبتًا إلى بوابة.

المنصات - macOS · Windows :: الشبكة العالمية.

يختار العنصر المنبثق موضعه بحسب العنصر المرجعي وحدود النافذة. يحصر الحوار المشروط تنقّل Tab داخله ويعيد التركيز عند الإغلاق.

استخدم `GlobalId` ثابتًا لنقل المحتوى المثبّت داخل النافذة نفسها. يعيد `Scope::render_retained` استخدام الشجرة الفرعية عند تساوي المدخلات.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في طبقات، قم بإزالة البلاك جاك، ثم اضغط على محرر التحرك والتحقق من أن النص والحساب قد تم حفظه.

## JSX

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### أوبراي

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) Modal layer with limited focus.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) - طبقة بوب فوق بجانب المرساة.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) - لوح ذو رأس.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) - a tip when focusing or pointing.

### نقل وتوجيه

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) Mount the knot in a tree or in a separate layer.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) هوية المكوّن بين والدي نفس النافذة
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) Preferred position of the panel relative to the anchor.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) يبقي النظرة المحسوبة على المدخلات المناسبة.

## القيود

- واحد GlobalId يتوافق مع نسخة واحدة نشطة في النافذة.عند التحويل، والحفاظ على النوع العقدي واضحة المفاتيح.
