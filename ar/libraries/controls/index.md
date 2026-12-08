# عناصر التحكّم

ابنِ نماذج بحقول مسمّاة وأزرار ومفاتيح تبديل وقوائم اختيار قابلة للبحث.

المنصات - macOS · Windows :: الشبكة العالمية.

يعرض `Field` التسمية والمساعدة ورسالة التحقّق بجوار الحقل. خزّن القيمة في النموذج أو حالة المكوّن.

استخدم `Select` للاختيار الفردي أو المتعدّد مع البحث. يمكنك رسم زر الفتح وصفوف الخيارات بنفسك.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

فتح التحكمات، تغيير قيمة الحقل وانقر فوق التقدم Select يظهر البحث والخيارات المتعددة.

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### الزر والحالة

- [`Button`](/api/rust/ffcrate/struct.Button.html) Size, variant, availability, loading and touch zone.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) A group of blues with independent actions.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) Measurable scale or expectation indicator.

### الحقول والاختيار

- [`Field`](/api/rust/ffcrate/struct.Field.html) Field with signature, hint, type of input and error.
- [`Select`](/api/rust/ffcrate/struct.Select.html) FF One or multiple choice, search and own design.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) Select, request and open the menu.
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) A flag with normal and mixed state.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) خيار حصري متبادل مع الملاحة لوحة المفاتيح.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) - Dual-position shift.

## القيود

- وصف الخطأ Field يظهر الحالة التي وضعتها التطبيق.يتم تنفيذ قواعد التحقق والتخزين من خلال المشهد الخاص بك.
