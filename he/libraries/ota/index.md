# עדכוני OTA

בדקו מראות HTTPS והתקינו את הגרסה התואמת החדשה ביותר אחרי אימות החתימה של החבילה.

macOS - Windows .

המעדכן בודק את אינדקס הגרסאות החתום, תאימות החבילה וגיבוב הקובץ. פרסמו את האינדקס והחבילה ב־GitHub Releases, ב־GitHub Pages או במראת HTTPS אחרת.

מעדכן המחשב מתקין חבילה מלאה שחתומה למערכת. הפורמטים המובנים הם PKG ל־macOS ו־MSIX ל־Windows.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

בחדרים, לחץ על צפה עדכונים, ולאחר מכן הורד ובדוק.מצב הבדיקה המובנה בודק את החתימה על הקובץ המקומי.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status}/>
            <Button key={check} action={check} label="Check fixture"/>
        </Column>
    }
}
```

## Rust API

### הגדרה וביטחון

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) App, ערוץ, גירסה, מראות ומפתחות קבועים.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) - בודק את המדדים ובחר את הגרסה.
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) מראה תוצאות והצעה תואמת.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) - גרסה השוואתית של השחרור.

### חבילה והתקנה

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) מוריד את החבילה ומבדוק את metadata חתום.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) - בדוק את חבילת ההתקנה המותקנת כבר מחוברת.
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html) נבדק חבילה לפני התקנת המערכת.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) - צעדים שניתן להציג ב-UI.

## הגבלות

- macOS התקנת מערכת PKG, Windows רישום MSIX.חתימה OTA וחתימה של חבילת ההתקנה המקומית מעורבים בדיקות שונות.
