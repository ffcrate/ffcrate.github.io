# FFCrate

הספרייה צריכה מתאם

18702 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/gfx-rs/wgpu)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Adapter, Surface, Device, Queue` | מתאם GPU מבודד |
| `RenderPass, shaders, textures` | Vector/Canvas, Image, Backend |

## הסבת התכונה

בנפרד את הממשק מעבור, מגבלות המכשיר, WGSL וצבעים.הזיזו Canvas פשוט, GPU מורכב לעזוב את פני השטח שלך ביישום קבלת.

### מכשיר, קודר ומשטח

שמור על GPU על המארח שלה.הסצינה מעבירה פקודות ונתונים, והמודל אינו מאחסן את פני השטח.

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

Play resize, המכשיר איבד, והחלפת תבנית.

### טקסט ואפקטים פשוטים

חישוב מה אתה יכול להביע עם גרפיקה מובנה. Leave the Shaders עם הצינור השרירותי למודול המתמחה.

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

השווה את אלפא, פרופיל צבע וזמן מסגרת.

[תיעוד הדוגמה](/he/components/backdrop-blur/)

## בדקו את התוצאה

בדוק עבור אובדן ההקשר, בילוי על פני השטח, DPR, אלפא, ומדפי גרפיקה על המטרה GPU.

## במה FFCrate תומך

לא ממשק WGSL ולא ה- WebGPU backend נכללים ב- FFCrate.

[תיעוד FFCrate](/he/api/#ffcrate-graphics) · [מקור ראשוני](https://wgpu.rs/)
