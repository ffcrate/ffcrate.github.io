# FFCrate

הספרייה צריכה מתאם

5,654 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/mono/SkiaSharp)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | Vector, Node, מובנה בגרפיקה |
| `SKSurface, shaders, ClipPath` | Canvas או מתאם GPU נפרד |

## הסבת התכונה

המרת פקודות פרימיטיביות SKCanvas, להניח הכנת משאבים ו- pixel, לשים אפקטים מורכבים וצללים GPU מאחורי משטח נבדק בנפרד.

### SKCanvas, צבע וטקסט

בנפרד את הנתיב סטטי, הצבע והטקסט.תרגם את הגיאומטריה הווקטורית בחלקים, שמירה על מערכת הקואורדינט.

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

השווה את החיצוני של שני ה- DPIs.

[תיעוד הדוגמה](/he/components/icon/)

### Surface, filters ו-Trep

עבור קטעי וידאו מורכבים ומסננים, לתאר את המינימום של האפשרויות. השתמש מטושטש מובנה בתסריט שמתאים.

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

לבדוק את השקיפות והריצה בקצה השכבה.

[תיעוד הדוגמה](/he/components/backdrop-blur/)

## בדקו את התוצאה

בדוק עבור מטושטש / clipping, פרמטרי טקסט, P3 / sRGB, יצוא וזיכרון.

## במה FFCrate תומך

ההשפעות של rasterizer ו- SkiaSharp אינן בשימוש ב- Canvas FFCrate.

[תיעוד FFCrate](/he/api/#ffcrate-graphics) · [מקור ראשוני](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
