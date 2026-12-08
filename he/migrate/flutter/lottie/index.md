# FFCrate

ארכיון תגיות: Partial Cover

32,786 GitHub - כוכבי אינטרנט ב-2026-12-04. [מקור אינדיקטור](https://github.com/airbnb/lottie-web)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## הסבת התכונה

פתחו JSON של Lottie או TGS עם `Lottie::parse`. בארכיון dotLottie בחרו קומפוזיציה עם `DotLottie::animation`. הפעילו את התכונה `lottie` כדי לצייר פריים בסצנה.

### טענו קומפוזיציה וציירו פריים

פרשו את הקובץ פעם אחת ושמרו את הקומפוזיציה באפליקציה. השתמשו ב־`Lottie::parse_with_assets` כש־JSON מפנה לקבצים שמטעין המשאבים מספק. העבירו לתצוגה את הפריים הנוכחי.

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**בדיקת השינויים**

פתחו קומפוזיציה מהחבילה והשוו לנגן המקורי את הפריים הראשון, האמצעי והאחרון.

### שמרו את מיקום הנגינה וטפלו באפקטים שאינם נתמכים

השתמשו ב־`Playback` למקטע ולזמן שחלף. ב־dotLottie 2 בחרו ערכה לפי שם עם `animation_with_theme` והשאירו את הפריים במעבר בין ערכות. אם `unsupported()` מדווח על אפקט שהאפליקציה צריכה, ספקו לקומפוזיציה משאב מרונדר מראש.

**בדיקת השינויים**

השהו בנקודת סימון, החליפו ערכה והמשיכו. בדקו שהפריים נשאר באותו מקטע.

## בדקו את התוצאה

בדוגמה Animation, נגנו את Orbit, השהו ובחרו Step. החליפו את לוח הצבעים ובדקו שמספר הפריים נשאר קבוע. השוו את הקומפוזיציה שלכם באותם פריימים בשני הנגנים.

## במה FFCrate תומך

המנוע תומך בצורות דו־ממד, גרדיאנטים, מסכות, מאטים, תמונות PNG וגליפים מיוצאים. אפקטים מתקדמים של After Effects, ביטויים ומכונות מצבים של dotLottie דורשים חלופה. לפני הפצה בדקו את Lottie::unsupported והשוו את הפריימים.

[תיעוד FFCrate](/he/libraries/animation/) · [מקור ראשוני](https://lottie.github.io/lottie-spec/1.0.1/)
