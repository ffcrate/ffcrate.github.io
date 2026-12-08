# FFCrate

ארכיון תגיות: Partial Cover

8,020 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/software-mansion/react-native-svg)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Svg, Path, Circle, viewBox` | ארכיון תגיות: Vector/Path or Typed Icons |
| `Defs, ClipPath, Mask, Animated Svg` | משאב וקטור, תנועה או נפילה |

## הסבת התכונה

Disa להרכיב ViewBox, שבילים, שבץ, ממלא, קליפים ו ⁇ s.תרגם pictograms דרך סטודיו אייקון, גיאומטריה אנימציה פשוטה ל Vector, ולבדוק רישומים מורכבים סטטיים כמשאבים.

### גיאומטריה, תגים וממדים

להביא את הקואורדינטות לתיבת התצוגה של המטרה, צבע את התפקיד הסימנטטי, גיפות פשוטות ניתן לאסוף בגפן.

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

השווה גבולות וצבע עם שני גדלים.

[תיעוד הדוגמה](/he/components/icon/)

### מסכות, ⁇ s ואנימציה

שינוי דינמי עם אנימציה של הצומת או מסלול.עבור מסכות ומסננים, לאשר את יכולות ההגשה, אם יש צורך, לעזוב את הרדאר משאבים.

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

**בדיקת השינויים**

השווה את הקצוות של המסכה ואת ההתנהגות לאחר שינוי הנושא.

[תיעוד הדוגמה](/he/libraries/animation/)

## בדקו את התוצאה

השווה גדלים ומלאים את הכלל, שינויים מוטבעים ומסגרות על שני DPIs.

## במה FFCrate תומך

FFCrate אינו לייבא גרף סצנת SVG מלא על כל מארח יליד.

[תיעוד FFCrate](/he/api/#ffcrate-graphics) · [מקור ראשוני](https://github.com/software-mansion/react-native-svg)
