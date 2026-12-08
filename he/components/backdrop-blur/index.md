# Backdrop blur

טשטשו תוכן מאחורי לוח שקוף למחצה.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/backdrop-blur/) · [דוגמה:](/playground/embed/components/backdrop-blur/)

## JSX

```rust
use ffcrate::{Color, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, image: Node) -> Node {
    view! { <Stack height={125.0}>
        {image}
        <Column backdrop_blur={10.0} background={Color::rgba(34, 54, 76, 120)} padding={12.0}>
            <Text text="Updated"/>
        </Column>
    </Stack> }
}
```

## דוגמה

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

## שיטות

- `backdrop_blur` (`f32`) - רדיוס סאפלינג בפיקסלים לוגיים.
- `background` ( `Color`) - הצל של השכבה על רקע מטושטש.
- `radius` (`f32`) – סיבוב הגבול של הפאנל.

### שכבה חצי שקופה

מיקום העמודים לאחר תמונת הרקע ב Stack.הרדיוס משפיע על הרקע מאחורי העמודים.חצי-שקיפות `background` מעל הפירוק שומר על קריאות החתימה.

### בדיקה על הבמה

לשנות את הקוטר בדוגמה ולהשוות את פרטי התמונה על פי לוח.הרינרים המקומיים וה Canvas משתמשים בפקסלים כבר נמשכים, ו DOM משתמשים בסרטן הרקע.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.backdrop_blur)
