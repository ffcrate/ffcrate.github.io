# الأيقونات وIcon Studio

حوّل مسارات SVG إلى خط TrueType، وقارن المحارف بملفاتها الأصلية، وولّد أسماء أيقونات ذات أنواع محدّدة.

المنصات - macOS · Windows :: الشبكة العالمية.

تحوّل أداة سطر الأوامر مسارات SVG إلى خط ومحارف بأسماء في Rust. في Icon Studio، قارن SVG الأصلي والمحرف الناتج في شبكتين قابلتين للتمرير.

سجّل عدّة خطوط أيقونات في التطبيق، واضبط الحجم واللون لكل استخدام للمحرف.

## البدء السريع

من جذور المخازن

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

في أيقونات الهدف / الدوكتاتور سوف تظهر الخط ، مكتوب Rust-إعلان و مرفق النتيجة.

## JSX

```rust
use ffcrate::{Align, ColorRole, IconSize, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Column align={Align::Center} gap={8.0}>
            <Icon glyph={glyph} icon_size={IconSize::L} color_role={color}/>
            <Button key={toggle} action={toggle} label="Change glyph"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Button key={toggle} action={toggle} label="Glyph from TTF"
                leading={<Icon glyph={glyph} color_role={color}/>}/>
    }
}
```

## Rust API

### الكوميديا

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) - Builds TTF and Rust description from local sources.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html) Family, enum name and existing base font.
- [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html) Compilation result and glyph data.

### الاتصال والرسم

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) -يتصل بعلامتك في التطبيق المحلي .
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) Typed correspondence of the symbol and the family.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) - يرسم a glyph with theme and size.

## القيود

- عند الجمع، أعط الستاتية TrueType إلى --base. يتم الاحتفاظ باللون الأصلي SVG في الأصلي للمقارنة، وتراث اللون المولود من الغليف.
