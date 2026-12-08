# Icon

اعرض رمزًا من مجموعة أيقونات محدّدة الأنواع بالحجم واللون المطلوبين.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/icon/) · [مثال على البناء](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## مثال

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## الطرائق

- `Node::icon` (`impl IconGlyph`) - قيمة النسيج من مجموعة من الرموز.
- `icon_size` (`IconSize`) - Glyph size from Xs to Xl.
- `color_role` (`ColorRole`) - لون غليف الأحادي الكروم.

### النمط المسمى

استيراد إينوم من حزمة الرموز التي تم إنشاؤها ونقل القيمة المحددة إلى `Node::icon`.النوع يحفظ رمز الرمز وعائلة الخط، بحيث يمكن استخدام مجموعتين على شاشة واحدة.

### اللون والاسم المتاح

`icon_size` يظهر الحجم والحدود في نفس الوقت.اللون يحدد دور الموضوع.يمنح الرمز دون نص مصحوب اسمًا أو يضعها في `Button::icon` مع اسم العمل.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
