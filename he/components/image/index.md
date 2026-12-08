# Image

התאימו תמונה למסגרת ובחרו איזה אזור להציג.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/image/) · [דוגמה:](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## דוגמה

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

## שיטות

- `src` ( `impl Into<String>`) - דרך לתמונה.
- `fit` ( `ImageFit`) - הכלל המתאים לגודל שהוקצה.
- `width / height` (`f32`) – הגבולות שבהם התמונה נמשכת.

### להירשם או למלא

השוואה `Contain` ו `Cover` בדוגמה האינטראקטיבית.הראשון מראה את התמונה כולה.השני ממלא את האזור ואת היבול אם יש צורך. `Stretch` מסדר רוחב וגובה באופן עצמאי.

### טקסט וטקסט אלטרנטיבי

העבירו נתיב למשאב שנגיש למארח. הוסיפו `accessible_name` לתמונה בעלת משמעות כדי שה־DOM יקבל ערך alt. `InlineImage::crop` קובע את החלק הגלוי של תמונה בתוך הטקסט.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
