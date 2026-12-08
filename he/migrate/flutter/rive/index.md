# FFCrate

יש להוסיף

1,275 כוכבים GitHub: Rive Native Runtime ב 2026-12-04. [מקור אינדיקטור](https://github.com/rive-app/rive-runtime)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Rive artboard, triggers, inputs` | סטטוס, תנועה, צוותים |
| `.riv assets, mesh, runtime` | וידאו: Vector Poss or Fallback Video |

## הסבת התכונה

להסיר את רשימת לוחות האמנות, מכונות המדינה, ו קלטות. עבור סצינות פשוטות, להזיז קווי מתאר, תנועה, וגרף מעבר מתואם. עבור מורכבים, לשמור על יצוא לתבנית שניתן לתקן יחד עם חוזה מדינה.

### פרמטרים

העברת קלטות והוראות המתנה. עבור נכס אינטראקטיבי, לאשר את החזרת או להעביר מצבים פשוטים לסצנות.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**בדיקת השינויים**

לתת את ההדק במהלך אנימציה פעילה ולהשוות את המעבר.

### יצוא ומילואים

התרחיש החזותי הבסיסי אקספרס Motion. Interactivity של ההרכב המורכב להציל את המתאם, סטטי או וידאו נופל מסכים בנפרד.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**בדיקת השינויים**

לבדוק את המסגרת החזותית ואת ההתנהגות המקובלת במצב לא מקוון.

## בדקו את התוצאה

בדוק את המעבר של קלטות מרובות, המסגרת הקודמת בביטול ויציבות הגודל של התבנית.

## במה FFCrate תומך

ייבוא ועורך Rive / אינטגרציה בזמן לא זמינים.

[תיעוד FFCrate](/he/libraries/animation/) · [מקור ראשוני](https://github.com/rive-app/rive-runtime)
