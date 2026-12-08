# Tooltip

اعرض تلميحًا قصيرًا عند التحويم أو تركيز لوحة المفاتيح.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/tooltip/) · [مثال على البناء](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## مثال

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## الطرائق

- `new` (`(GlobalId, u64, impl Into<String>)`) - Tip ID, anchor key and text.
- `Node::key` (`u64`) - A stable, explicit key is transmitted to the anchor.

### نصيحة إضافية قصيرة

Link Tooltip إلى مفتاح الزر لشرح وحدة العمل أو القياس. يتم وضع التعليمات اللازمة لملء النموذج في مرئي `Field::help`.

### طرق فتح

عرض المؤشر أو تحويل التركيز عن طريق لوحة المفاتيح. للتفاعل مع الأزرار والروابط، استخدم Popover.

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
