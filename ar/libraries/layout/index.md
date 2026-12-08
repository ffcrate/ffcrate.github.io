# التخطيط والقوائم

رتّب العناصر الأبناء بتخطيط Flex أو Grid. استخدم التمرير والصفوف الافتراضية للقوائم الطويلة.

المنصات - macOS · Windows :: الشبكة العالمية.

اضبط الاتجاه والفجوة والمحاذاة على `View`. استخدم مسارات ثابتة أو نسبية للشبكة، أو مكدّسًا لتراكب العناصر.

يثبّت `FlashList` و`VirtualRows` نطاقًا حول منطقة العرض. أعطِ حاوية التمرير مفتاحًا ثابتًا واستخدم معرّف السجل مفتاحًا للصف.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

افتح التخطيط ومقارنة المسارات الثابتة والمرنة.في القوائم هناك تدور وتصور.

## JSX

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### حاويات

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) - Locates daughter nodes horizontally.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) - Locates daughter nodes spiritually.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) Creates a grid with fixed and shared tracks.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) - Set the child elements in order.

### الوسوم والقوائم

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) Scrolling شجرة البنت في منطقة محدودة.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) Virtualizes Flash Item strings.
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) Virtualizes its own nodes with a given string altitude.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html) Holds a long panel in the visible part of its container.

### النوع

- ويوضح [`Track`](/api/rust/ffcrate/enum.Track.html) المسار في أكياس منطقية أو أجزاء من الفراغ الحر.
- [`Align`](/api/rust/ffcrate/enum.Align.html) - Selects transverse axis alignment.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html) Stores the ID, text and additional signature of the line.

## القيود

- قم بتعيين المفتاح إلى عقدة الدوران والحد من ارتفاعها.لخطوطك الافتراضية الخاصة ، يجب أن يتطابق الارتفاع المختار مع ترتيبها.
