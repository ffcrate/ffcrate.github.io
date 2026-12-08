# תגובה Native Skia - FFCrate

ארכיון תגיות: Partial Cover

8,799 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/wcandillon/react-native-skia)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | פקודות רנדר, BackdropBlur, GPU Fiter |

## הסבת התכונה

נניח Canvas לתוך Path, תמונות, טקסט, קליפים וקומפוזיציה.תרגם גיאומטריה פשוטה ל Vector / Canvas, לבדוק את הצלרים ב ffcrate-graphics ו backend ספציפי.

### גאומטריה, טקסט ובד

להרכיב את התמונה לתוך גיאומטריה פשוטה, תמונות, וטקסט. סמלים Vector ניתן לשים כמו Vector או גופן מטיפוס.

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

**בדיקת השינויים**

השווה את התמונה עם DPI אחר ואת גודל הגופן.

[תיעוד הדוגמה](/he/components/icon/)

### קליפטון, מסננים ומצליחים

עבור מטושטש מובנה, לבדוק את הגבולות ואת העלות של נסיגה. Runtime להעביר את הגיבוי נתמך או לעזוב מאחורי מתאם GPU.

`backdrop_blur.rs`

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

**בדיקת השינויים**

לקחת גלולה ולהשוות את גבולות ההשפעה.

[תיעוד הדוגמה](/he/components/backdrop-blur/)

## בדקו את התוצאה

בדוק את הקריטריונים על DPIs שונים, פרופיל צבע, סולם טקסט ותקציב המסגרת.

## במה FFCrate תומך

ה- Skia API , אפקטים SVG ו- cross-platform runtime shadowrs אינם מסופקים.

[תיעוד FFCrate](/he/api/#ffcrate-graphics) · [מקור ראשוני](https://github.com/Shopify/react-native-skia)
