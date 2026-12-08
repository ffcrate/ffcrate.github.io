# Grid

סדרו תוכן ברשת עם עמודות ברוחב קבוע או יחסי.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/grid/) · [דוגמה:](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## דוגמה

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## שיטות

- `columns` (`Iterable<Track>`) - מפרט את הגודל ומספר העמודות.
- `Track::Pixels / Track::Fr` ( `f32`) - גודל בפיקסלים לוגיים או חלק מהרוחב שנותר.
- `gap` (`f32`) - הפער בין תאים ושורה.

### קבוע ושיתוף עמודים

לחלק את רוחב קבוע תחת מספר הקו ולתת את השאר לתיאור.הטריקים `Fr(1.0)` ו `Fr(2.0)` מחלקים את השאר ביחס אחד לשני.

### גובה השורה

תת-תאים למלא את התאים בסדר.הרנדר המקומי משתמש בגובה התוכן הגבוה ביותר בשורה.לרשומות עם סיווג וכתובות, השתמשו בטבלה.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
