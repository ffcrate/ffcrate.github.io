# ButtonGroup

اجمع الأزرار المتجاورة بصريًا مع إبقاء إجراء مستقل لكل زر.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/button-group/) · [مثال على البناء](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## مثال

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## الطرائق

- `new` (`Iterable<Button>`) - Buttons in visual group order.
- `Button::selected` (`bool`) - يسجل الزر النشط عندما تتحكم المجموعة في الطريقة.

### الأفعال المرتبطة

يضع المجموعة الأزرار في خط واحد مع الحد الأدنى من الانحناء والزوايا المستقيمة.هذا مناسب للتبديل بين السجلات أو الأدوات المرتبطة.

### المفاتيح والعمل

كل زر يضع مفتاحًا فريدًا ومعرفة عملك الخاصة. حفظ حالة الاختيار في النموذج وإرسال `selected` زرًا محددًا.

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
