# הנפשות

הנפישו שינויי מאפיינים ומשוב ללחיצה בעזרת משך ועקומת תנועה משותפים.

macOS: Windows

`Transition` קובע מאפיין, משך ועקומת תנועה. המנוע המקומי מחשב את הערך בציור, ומנוע ה־DOM משתמש במעברי CSS.

מעברים מתחשבים בהפחתת תנועה. כדי לנגן קובץ עיצוב, טענו Lottie או dotLottie וציירו פריימים בסצנה. [הסבת Lottie](/he/migrate/react-native/lottie/)

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

במדפסת, לחץ על Advance ולחץ על אפקט הטעינה.במקור Storybook גם האנטומיה של הלוח השמאלי מתארת.

## JSX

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

## שימוש

```rust
use ffcrate::{Animate, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={8.0}>
            <Spacer key={31} width={width} height={22.0} class="bg-accent rounded-lg"
                    transition={motion}/>
            <Button key={toggle} action={toggle} label="Change width"/>
        </Column>
    }
}
```

## Rust API

### המעבר

- [`Transition::new`](/api/rust/ffcrate/struct.Transition.html#method.new) מפרט רכוש ומשך במילימטרים.
- [`Animate`](/api/rust/ffcrate/enum.Animate.html) - תכונות אנימציה זמינות.
- [`Easing`](/api/rust/ffcrate/enum.Easing.html) - צורת עקומת אינטרפולציה.
- [`Node::transition`](/api/rust/ffcrate/struct.Node.html#method.transition) - מעבר לצומת.

### תגובה אינטראקטיבית

- [`Node::ripple`](/api/rust/ffcrate/struct.Node.html#method.ripple) מוסיף תגובה חזותית לעיתונות.
- [`Progress::loading`](/api/rust/ffcrate/struct.Progress.html#method.loading) - כולל אפקט הציפייה.
- [`Ui::set_reduced_motion`](/api/rust/ffcrate/struct.Ui.html#method.set_reduced_motion) - Informs the Native serer of theהעדפה לתנועה.

## הגבלות

- אינטרפולציה מתבצעת כאשר אותו כפתורים מקבלים ערך חדש של תכונות.Native Canvas ו DOM לוקחים בחשבון את העדפה של תנועה מופחתת.
