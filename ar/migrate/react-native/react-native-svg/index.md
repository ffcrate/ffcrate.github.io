# FFCrate

المكتبة؛ التغطية الجزئية

8,020 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/software-mansion/react-native-svg)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Svg, Path, Circle, viewBox` | ناقلات/مادة أو متجانسات مطبعة |
| `Defs, ClipPath, Mask, Animated Svg` | موارد ناقلات أو تحركات أو هبوط |

## انقل الوظيفة

(بوكس)، مسارات، سكتات، مليئات، مشابك ودرجات، تحويل صور من خلال استوديو إيكون، قياس هندسي بسيط إلى (فيكتور)، والتحقق من الرسومات المعقدة الثابتة كموارد.

### الهندسة والعلامات والأبعاد

أحضر الإحداثيات إلى صندوق الرؤية الهدف، لون الدور الرملي، الجليفات البسيطة يمكن جمعها في الخط.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**التحقّق من التغييرات**

Compare bounds and color with two sizes.

[مرجع المثال](/ar/components/icon/)

### الأقنعة والمواقف والتقديرات

التحول الديناميكي بتصوير العقد أو المسار، بالنسبة للأقنعة والمرشحات، يؤكدون قدرات الصنع، إذا لزم الأمر، ويتركون جهاز القاذورات.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Compare the edges of the mask and the behavior after changing the topic.

[مرجع المثال](/ar/libraries/animation/)

## تحقّق من النتيجة

Compare sizes and fill rule, embedded transformations and frames on two DPIs.

## ما يدعمه FFCrate

FFCrate لا يستورد رسما كاملا على موقع SVG على كل مضيف محلي.

[توثيق FFCrate](/ar/api/#ffcrate-graphics) · [المصدر الرئيسي](https://github.com/software-mansion/react-native-svg)
