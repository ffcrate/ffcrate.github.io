# Text

اعرض تسمية أو فقرة أو عنوانًا بالخط والتفاف السطر المناسبين للتخطيط.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/text/) · [مثال على البناء](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## مثال

```rust
use ffcrate::{Node, hooks::Scope, view};

fn text(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column gap={7.0}>
            <Heading level={2} text="Project summary" font_size={22.0} bold/>
            <Text text="Recent updates and activity by project" wrap/>
        </Column>
    }
}
```

## الطرائق

- `text` (`impl Into<String>`) - محتويات النص.
- `font / font_size / bold` (`String / f32 / bool`) - الرأس والحجم والتشبع.
- `wrap` (`bool`) - يكسر النص إلى عدة خطوط على امتداد عرض العقد.

### النمط

استخدام `heading(level)` لعناوين الوثيقة و `label()` للنص العادي `font_size` و `bold` و `color_role` إدارة الرسم بغض النظر عن HTML السمانتيك.

### توقيعات طويلة

تحويل `wrap(true)` وإعطاء الوالد عرض محدود Select معنى دور اللون بحيث يحتفظ التوقيع بالتناقض المناسب عند تغيير الموضوع.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
