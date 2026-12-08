# Spacer

احجز مسافة ثابتة أو املأ المساحة المتبقية.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/spacer/) · [مثال على البناء](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## مثال

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## الطرائق

- `width / height` (`f32`) - حجم الفترة الثابتة.
- `flex` (`f32`) - حصة المساحة الحرة على طول محور الوالدين.

### مكان ثابت

استخدم `width(20.0)` بين عنصرين في Row أو `height(12.0)` داخل Column. استخدم `gap` عندما يكون التباعد موحّدًا في المجموعة.

### مكان مرن

واحد `flex(1.0)` بين العنوان والزر سوف تحرك الزر إلى الحافة. اثنين من الفجوات المرنة مع نفس المؤشرات مركز المحتوى بينهما.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
