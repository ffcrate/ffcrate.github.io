# עיצוב

השתמשו בתפקידי צבע שמתחלפים עם הערכה הבהירה או הכהה ובמחלקות לריווח, פריסה ומצבים.

macOS: Windows

השתמשו בתפקיד סמנטי לצבע שעוקב אחר הערכה. בחרו גוון קבוע לסדרה בתרשים שצריכה להופיע באותו צבע בשתי הערכות.

מחלקות קובעות צבעים, מרווחים, פריסה ומצבי אינטראקציה. מאפייני Rust יכולים להעביר מידות וערכים שתלויים במצב.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

ב-Semantic tokens, השווה כל תפקיד בתמונה בהירה וחשוכה.

## JSX

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} class="p-3 gap-2 bg-accent rounded-lg">
            <Text class="text-on-accent" text="Accent color role"/>
            <Button key={toggle} action={toggle} label="Light / dark"/>
        </Column>
    }
}
```

## Rust API

### צבע ונושא

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) - אור ותבנית אפלה.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) בוחר את הצבע של התפקיד הסמנטי בנושא מסוים.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) קנה מידה קבוע עבור גרפים ודמיון.

### כיתות וסגנונות

- [`classes!`](/api/rust/ffcrate/macro.classes.html) בודקת את הכלים בשלב ההרכבה.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) הערך של הנכס עם תנאי היישום.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) - מציין נושא לצוללת.

## הגבלות

- השתמש במצב של ממשק ColorRole. עבור גודל נתונים קבוע, לקחת צל של Hue.
