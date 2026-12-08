# פתחו את החלון הראשון

פתחו את Night Signal ובדקו איך סצנה ב־Rust מספקת את התוכן של חלון מקורי.

[סקירה מהירה](/he/guides/start/index.md)

## הריצו את הדוגמה {#run}

הריצו את הפקודה ממאגר FFCrate עם גרסת Rust יציבה. ב־macOS התקינו את כלי שורת הפקודה של Xcode. ב־Windows התקינו את ערכת הכלים של Rust ל־MSVC ואת כלי הבנייה של C++. [התקנת Rust](https://www.rust-lang.org/tools/install)

```sh
cargo run --locked --offline -p ffcrate-night-signal -- first-window
```

ייפתח חלון שבו Relay at Dusk מופיע לצד צילום של רדיו־טלסקופ. הצרו את החלון עד שהתמונה תעבור מעל הכותרת. הארגומנט שאחרי `--` בוחר את שלב הדוגמה.

## חברו את הסצנה לחלון {#entry}

`Application` מפעיל את המארח המקומי עם הסצנה. `WindowSpec` קובע את הגודל והכותרת ההתחלתיים של החלון. בזמן עיבוד האירועים המארח מעביר ל־`Scene::view` את החלון והנתיב לציור.

```rust src/main.rs
fn start(lesson: Lesson, path: &str) -> Result<(), String> {
    let scene = NightSignal::new(lesson, path).poll_on_native();
    Application::new(scene)
        .task(POLL_PLAYHEAD, || {
            std::thread::sleep(Duration::from_millis(330));
            Ok(String::new())
        })
        .run(WindowSpec::new("Night Signal", "/", 870, 670))
}
```

## קבעו את גובה אזור הגלילה {#tree}

ב־`artwork.rs` הכותרת, אזור הגלילה והנגן האופציונלי מסודרים בטור. אזור הגלילה תופס את שאר הגובה בעזרת `flex(1.0)`. כשהקטלוג גדל, הכרטיסים נגללים בתוך האזור והנגן נשאר גלוי מתחתיו.

```rust src/artwork.rs
pub(crate) fn shell(
    lesson: Lesson,
    route: &str,
    page: Node,
    dock: Option<Node>,
    wide: bool,
) -> Node {
    let bottom = (!wide && lesson >= Lesson::Navigation)
        .then(|| crate::panel::bottom_navigation(route, lesson));
    view! {
        <View class="flex-1" theme={Theme::Dark} background={PAGE}>
            {header(lesson, route, wide)}
            <ScrollView class="flex-1" key={if route == "discover" { 10 } else { 11 }} padding_xy={(16.0, 10.0)}>
                {page}
            </ScrollView>
            <View padding_xy={(if wide { 14.0 } else { 12.0 }, 6.0)} gap={7.0}>
                {dock}
                {bottom}
            </View>
        </View>
    }
}
```

שנו את הריווח בשולי אזור הגלילה מ־`16.0` ל־`24.0` והריצו שוב. הכרטיס המומלץ יתרחק משני הקצוות והכותרת תישאר במקומה.

## צרו פרויקט נפרד {#own-project}

כשתרצו ליצור אפליקציה נפרדת, הפעילו את מחולל הפרויקטים. הוא ייצור אפליקציה ו־Storybook שחולקים ספריית ממשק מקומית. אפשר להמשיך בקורס דרך דוגמת Night Signal.

```sh
tools/agent/ffcrate-agent new listening-app --directory ../listening-app
cd ../listening-app
cargo run --locked --offline
```

ב־PowerShell, הפעילו את המחולל באמצעות `python tools/agent/ffcrate-agent new listening-app --directory ../listening-app`. [מבנה הפרויקט](/he/guides/project-structure/)
