# FFCrate

ארכיון תגיות: Partial Cover

31767 GitHub כוכבים ב 2026-12-4. [מקור אינדיקטור](https://github.com/greensock/GSAP)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | תנועה, טימינג, רצף של שלבים |
| `context.revert, ScrollTrigger, matchMedia` | גליל, תצוגה, אפקט מחזור חיים |

## הסבת התכונה

צמצם את ציר הזמן למסגרות מפתח, לחזור אחורה ולזמן את מדידות Replace DOM עם קואורדינטות מפורשות. ScrollTrigger Plots להתאים תצוגות ואירועים לגלול.

### ציר הזמן, מ-To וניהול

נניח את ציר הזמן לתנוחות ועיכובים, ציין כיצד ההתחלה מחושבת כאשר אתה מבטל או הפוך.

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

Restart את המעבר באמצע ולוודא שהוא רציף.

[תיעוד הדוגמה](/he/libraries/animation/)

### ScrollTrigger וניקוי

התקדמות הקישור כדי להתחיל בפועל.מנויים ואנימציה ברורים כאשר תנאים בלתי חשובים ומשתנים.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**בדיקת השינויים**

Scroll למטה, גודל וחזור למצב הקודם שלך.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

השוואת חיפוש, הפוך, שיחות סיום ומסגרות באותו ציר עם תנועה מופחתת.

## במה FFCrate תומך

JS plugins GSAP ו- DOMמגילת גורמים להעברה נפרדת.

[תיעוד FFCrate](/he/libraries/animation/) · [מקור ראשוני](https://gsap.com/docs/v3/)
