# Column

رتّب العناصر الأبناء رأسيًا وفصّل بينها بمسافة موحّدة.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/column/) · [مثال على البناء](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## مثال

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## الطرائق

- `gap` (`f32`) - Distance between daughter nodes in logical pixels.
- `align` (`Align`- المواءمة العكسية لمواد الابنة.
- `flex` (`f32`) - حصة الحيز الحر الذي يحصل عليه العقيد في النهر الأم.

### التدفق الرأسي

جمع الحقول التوقيع والوصول والإشارة في كتلة واحدة `gap` يضع فجوة بين الجيران و `padding` يترك الحقول على حواف العمود بأكمله.

### توزيع المكان

اضبط `flex(1.0)` للجزء القابل للتمرير ليملأ المساحة المتبقية بين رأس العمود وتذييله. يتحكّم `Align` في المحاذاة الأفقية داخل العمود.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
