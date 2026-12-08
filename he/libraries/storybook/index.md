# Storybook

נסו סצנות משותפות במארחים מקומיים ובווב, שנו את הפרמטרים והריצו דוגמאות JSX.

macOS: Windows

`ffcrate-gallery-scene` מחזיק את הדוגמאות המשותפות. `ffcrate-gallery` פותח אותן במחשב ו־`ffcrate-web-storybook` מייצא אותן ל־HTML ול־Wasm.

מארח ניפוי השגיאות המקומי יכול לטעון מחדש את מודול הסצנה מ־`ffcrate-gallery-live-scene`. התיעוד מציג דוגמאות מוטמעות מהדפדפן.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

בחרו רכיב, ספרייה, מסך או תרחיש בסרגל הצד. סיפורים משותפים מופיעים בדפדפן ובקטלוג המקורי.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Button key={switch} action={switch} label={label}/>
            <View class="gap-2">{rows}</View>
        </View>
    }
}
```

## Rust API

### קטלוג

- [`Story`](/api/rust/ffcrate_gallery_scene/catalog/struct.Story.html) שם, תיאור, פלטפורמה ותפקוד הבנייה של שלב.
- [`StoryView`](/api/rust/ffcrate_gallery_scene/catalog/struct.StoryView.html) מודל, הגדרות דף ומארח נוכחי.
- [`Availability`](/api/rust/ffcrate_gallery_scene/catalog/enum.Availability.html) כללי, יליד או היסטוריה של הדפדפן.
- [`catalog::listed`](/api/rust/ffcrate_gallery_scene/catalog/fn.listed.html) סיפורים זמינים במארח.

### האורחים

- [`Gallery`](/api/rust/ffcrate_gallery_scene/struct.Gallery.html) - סצנה ומטפלים של קטלוג הילידים.
- [`Storybook`](/api/rust/ffcrate_web_storybook/struct.Storybook.html) - סצנת קטלוג לדפדפן.

## הגבלות

- פרופילי הדפדפן משחזרים את מידות המכשיר ואת האזורים הבטוחים. בדקו תכונות מערכת ביישום המקורי בפלטפורמת היעד.
