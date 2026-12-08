# פריסה ורשימות

סדרו רכיבים עם Flex או Grid. ברשימות ארוכות השתמשו בגלילה ובטעינת שורות לפי אזור התצוגה.

macOS: Windows

הגדירו כיוון, מרווח ויישור על `View`. ברשת השתמשו ברצועות קבועות או יחסיות, ובמחסנית להנחת רכיבים זה מעל זה.

`FlashList` ו־`VirtualRows` מחברים טווח סביב האזור הגלוי. תנו למכל הגלילה מפתח יציב ולכל שורה את מזהה הרשומה שלה.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

פתח את הפריסה והשווה מסלולי קבוע וגמישים.בשיחות יש סיבוב וירטואליזציה.

## JSX

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### מחסנים

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) - Locates Daughter nodes אופקית.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) - Locates Daughter nodes אנכית.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) יוצר רשת עם מסלולים קבועים ומשתפים.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) - הגדר את האלמנטים של הילד.

### רשימה ורישום

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) Scrolling את עץ הבת באזור מוגבל.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) Virtuals FlashItem מיתרים.
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) מממשת את הצמתים שלה עם גובה מיתר מסוים.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html) מחזיק פאנל ארוך בחלק הגלוי של מיכל שלה.

### סוגים

- [`Track`](/api/rust/ffcrate/enum.Track.html) מפרט את המסלול בפיקסלים לוגיים או שברים של חלל חופשי.
- [`Align`](/api/rust/ffcrate/enum.Align.html) - בחר היערכות של ציר הפוך.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html) מאחסנת את מזהה, טקסט וחתימה נוספת של השורה.

## הגבלות

- הגדר את המפתח לנקודת הסיבוב ולהגביל את גובהו.על הקווים הווירטואליים שלך, הגובה שנבחר חייב להתאים את הפריסה שלהם.
