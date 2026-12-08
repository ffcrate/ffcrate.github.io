# RadioGroup

احتفظ بخيار محدّد واحد في المجموعة وتنقّل بين الخيارات بمفاتيح الأسهم.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/radio-group/) · [مثال على البناء](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## مثال

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## الطرائق

- `new` (`(U64, text, Iterable<Radio>)`) - Group key, name and options in order of navigation.
- `Radio::enabled` (`bool`) - باستثناء خيار التبديل من ملاحــة لوحة مفاتيح المجموعة.

### نموذج واحد للاختيار

Select `checked` كل Radio مقارنة مع الهوية من الخيار المختار عند النقر، أدخل الهوية بحيث يتم تحديث المؤشرات في نفس الوقت.

### لوحة المفاتيح

في DOM يأخذ المجموعة موقفًا واحدًا في ترتيب علامة التبويب.تحرك الرماة التركيز والاختيار من خلال الخيارات المتاحة.أعط المجموعة اسمًا ، على سبيل المثال ، "المؤشر".

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
