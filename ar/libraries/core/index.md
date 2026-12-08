# نواة FFCrate

ابنِ مشهدًا من الحالة، وعالج الإجراءات وارسم شجرته على Canvas أصلية أو في DOM المتصفح.

المنصات - macOS · Windows :: الشبكة العالمية.

يبني `Scene::view` شجرة العقد من النموذج. يمرّر المضيف الإدخال إلى `Scene::update` وينفّذ أوامر النافذة ويرسم الشجرة التالية.

ثبّت مفاتيح العقد للحفاظ على التركيز وموضع التمرير وحالة المحرّر. تدعم النواة `no_std` مع `alloc`. تحتاج اللوحة المضمّنة إلى مضيف للإدخال والرسم.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate --example counter
```

في النافذة المفتوحة، اضغط على زيادة.تغير معنى المشهد وسوف يظهر المضيف شجرة جديدة.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### المشهد والحالة

- وتقوم مؤسسة [`Scene`](/api/rust/ffcrate/trait.Scene.html) ببناء شجرة، وتطبق الإجراءات، وتتلقى أحداث دورة الحياة.
- [`Model`](/api/rust/ffcrate/struct.Model.html) Stores the values and state of the assembled components.
- [`View`](/api/rust/ffcrate/struct.View.html) Determines the window and route for which the tree is built.
- [`Action`](/api/rust/ffcrate/struct.Action.html) Delivers event type, target key, value and coordinates.

### الوسواس والخداع

- [`Node`](/api/rust/ffcrate/struct.Node.html) A node of text, container or interactive element.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) Measures wood, processes input and draws through Canvas.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) A سحب عقد ينفذه المضيف.

## القيود

- عند إدخال المفاتيح، حدد قيم فريدة داخل النافذة.مفتاح و ID العمل له غرض مختلف.
