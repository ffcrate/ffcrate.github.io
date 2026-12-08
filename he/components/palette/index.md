# Palette

בחרו גוון מסולם צבעים או תפקיד סמנטי שעוקב אחר הערכה הנוכחית.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/palette/) · [דוגמה:](/playground/embed/components/palette/)

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! { <Column background_role={ColorRole::Surface} class="p-3 rounded-lg">
        <Text color_role={ColorRole::Positive} text="Task complete"/>
    </Column> }
}
```

## דוגמה

```rust
use ffcrate::{ColorRole, Node, Track, hooks::Scope, view};

fn palette(cx: &mut Scope<'_>) -> Node {
    let highlighted = match knob(cx, "palette", "tone") {
        "positive" => ColorRole::Positive,
        "danger" => ColorRole::Danger,
        _ => ColorRole::Accent,
    };
    let height = knob(cx, "palette", "scale").parse::<f32>().unwrap_or(36.0);
    let swatches = [
        (highlighted.name(), highlighted, ColorRole::OnAccent),
        ("Surface", ColorRole::Surface, ColorRole::Text),
        ("Control", ColorRole::Control, ColorRole::Text),
    ]
    .map(|(name, background, text)| {
        view! {
            <Text text={name} height={height} font_size={12.0} padding={8.0} radius={8.0}
                  background_role={background} color_role={text}/>
        }
    });
    view! {
        <Grid class="gap-2" columns={[Track::Fr(1.0); 3]}>{swatches}</Grid>
    }
}
```

## שיטות

- `ColorRole::shade` (`Theme → (Hue, u16)`) - מראה את הגודל והשלב של התפקיד בנושא הנבחר.
- `ColorRole::resolve / Hue::color` (`Theme / u16 → Color`) - מחזיר את צבע התפקיד או את גוון קבוע של הסולם.
- `Node::theme` ( `Theme`) - מפרט נושא אור או כהה לצוללת.

### תפקידי הנושא

הגדר את הצבע של הכפתור והטקסט באמצעות תפקידים, למשל `Accent` ו `OnAccent`.כאשר אתה משנה נושא FFCrate הוא נותן את הצבעים הנדרשים.

### צל קבוע

`Hue::color` בוחרת את הסולם הספציפי.שימוש בו עבור צבע קבוע קבוע.תמונות, רקע נייטרלי וטקסט רגיל הם נוחים יותר להגדיר דרך `ColorRole`.

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
