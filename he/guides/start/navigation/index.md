# פתחו מיקס וחזרו לתוצאות החיפוש

השתמשו במחסנית ניווט למצב המסכים ובמזהה המיקס כדי לדעת אילו מיקסים נשמרו.

[סקירה מהירה](/he/guides/start/index.md)

## עברו למסך הפרטים וחזרו {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

חפשו `glass`, פתחו את Glass Tide ובחרו `Save`. לחצו על `Back` ובדקו שהשאילתה עדיין בשדה. פתחו את `Saved` מהלשוניות בתחתית בטלפון או מהכותרת בחלון רחב. Glass Tide אמור להופיע ברשימה.

## בנו את הנתיב מתוך רשומת הרצועה {#stack}

הכרטיס שולח את מזהה המיקס. הסצנה מחפשת אותו בקטלוג ודוחפת למחסנית נתיב כמו `track/glass`. `NavigationStack::render` מצייר את המסך הפעיל. שדה החיפוש לוקח את מפתח התחום מרשומת הקטלוג במחסנית.

```rust src/lib.rs
fn stack(model: &Model, window: u64) -> NavigationStack {
    NavigationStack::load(model, window, "night-signal", "discover")
}

fn navigate(model: &mut Model, action: &Action, stack: &mut NavigationStack) -> bool {
    match action.id {
        DETAIL => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                stack.push(model, format!("track/{}", track.slug));
            }
        }
        LIBRARY if stack.current().route() != "saved" => {
            stack.push(model, "saved");
        }
        HOME => {
            stack.pop_to_root(model);
        }
        BACK => {
            stack.pop(model);
        }
        SAVE => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                let key = saved_key(action.window, track);
                let next = if model.get(&key) == "yes" { "" } else { "yes" };
                model.set(key, next);
            }
        }
        _ => return false,
    }
    true
}
```

## שמרו לפי מזהה המיקס {#instance}

מפתח במחסנית מזהה ביקור אחד במסך. שמרו את סימון המיקס במודל החלון לפי מזהה המיקס כדי לראות אותו גם בביקור הבא. הדוגמה מחזיקה את הרשימה בזיכרון. כדי לשחזר אותה בזמן ההפעלה, שמרו את המזהים בקובץ או במסד נתונים. [ניווט ניווט](/he/libraries/routing/) · [אחסון אחסון](/he/libraries/storage-options/)

## הסירו את המיקס השמור {#exercise}

פתחו את Glass Tide מתוך `Saved` והסירו אותו. חזרו ובדקו שרשימת המיקסים השמורים ריקה. בחרו `Discover` וודאו שבשדה החיפוש עדיין מופיע `glass`.
