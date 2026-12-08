# Palette

اختر درجة من سلّم الألوان أو دورًا دلاليًا يتبع المظهر الحالي.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/palette/) · [مثال على البناء](/playground/embed/components/palette/)

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! { <Column background_role={ColorRole::Surface} class="p-3 rounded-lg">
        <Text color_role={ColorRole::Positive} text="Task complete"/>
    </Column> }
}
```

## مثال

```rust
use ffcrate::{ColorRole, Node, Track, hooks::Scope, view};

fn palette(cx: &mut Scope<'_>) -> Node {
    let highlighted = match knob(cx, "palette", "tone") {
        "positive" => ColorRole::Positive,
        "danger" => ColorRole::Danger,
        _ => ColorRole::Accent,
    };
    let height = knob(cx, "palette", "scale").parse::<f32>().unwrap_or(36.0);
    let swatches = [
        (highlighted.name(), highlighted, ColorRole::OnAccent),
        ("Surface", ColorRole::Surface, ColorRole::Text),
        ("Control", ColorRole::Control, ColorRole::Text),
    ]
    .map(|(name, background, text)| {
        view! {
            <Text text={name} height={height} font_size={12.0} padding={8.0} radius={8.0}
                  background_role={background} color_role={text}/>
        }
    });
    view! {
        <Grid class="gap-2" columns={[Track::Fr(1.0); 3]}>{swatches}</Grid>
    }
}
```

## الطرائق

- `ColorRole::shade` (`Theme → (Hue, u16)`) - تبين حجم ومرحلة الدور في الموضوع المختار.
- `ColorRole::resolve / Hue::color` (`Theme / u16 → Color`) - يعيد لون الدور أو الهيكل الدائم للمقياس.
- `Node::theme` (`Theme`) - يحدد موضوعا خفيفا أو مظلما لجزء فرعي.

### أدوار الموضوع

إعداد لون الزر والنص من خلال الأدوار، على سبيل المثال `Accent` و`OnAccent` عند تغيير موضوع FFCrate يعطي الظلال اللازمة.

### الظل ثابت

`Hue::color` يختار مقياسًا محددًا، ويستخدمه لون ثابت، ويسهل وضع اللوحات والخلفية النيوترالية والنص العادي `ColorRole`.

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
