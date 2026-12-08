# צילום: FFCrate

API וסטנדרטים צריכים מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | מקורות Render ומארח GPU נפרד |
| `MTLRenderPipelineState, Metal shader` | Vector/compositor או GPU מתאם |

## הסבת התכונה

משאבים נפרדים, עוברים, צלרים וסנכרון. להעביר את היישומים הבסיסיים ל- Vector/GlView, שמור את צינורות המתכת שלך כמשטח פלטפורמה.

### מכשירים, משטחים ומרקמים

שמור את בעל השטח הילידים אם הסצנה דורשת פקודות מתכת.עבור פקודות ברורות וגדלים, וקישור שחרור משאבים אל המארח.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

בדוק עבור אובדן פני השטח ושינוי גודל ללא דליפה.

### פילטרים והתאמה חזותית

כדי לטשטש, לנסות את ההשפעה המובנה, עבור הצלמים שלך, לתקן את הקלטים ולהשאיר את ה backend.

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

משווה שקיפות וסקאלה בתצוגה רגילה ורטינה.

[תיעוד הדוגמה](/he/components/backdrop-blur/)

## בדקו את התוצאה

השוואת מסגרת, פורמט צבע, צו שחרור משאבים, והחלפת בין foreground / ⁇ .

## במה FFCrate תומך

אין צלי מתכת נפוצים להמיר או יציב GPU API עבור כל המארחים.

[תיעוד FFCrate](/he/api/#ffcrate-graphics) · [מקור ראשוני](https://developer.apple.com/documentation/metal)
