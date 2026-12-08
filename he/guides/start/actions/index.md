# סננו מיקסים לפי אווירה

שלחו מהכפתור המותאם אישית את האווירה שנבחרה לסצנה והציגו את המיקסים המתאימים.

[סקירה מהירה](/he/guides/start/index.md)

## נסו את הסינון {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

בחרו `Focus` כדי לראות את Relay at Dusk ואת Blue Hour, ובחרו `Unwind` כדי לראות את Glass Tide. `All` מחזיר את שלושת הכרטיסים. המיקס המומלץ נשאר במקומו.

## תנו לכפתורים מזהה פעולה משותף {#dispatch}

`<Pressable>` מטפל בהפעלה, בריחוף ובמיקוד מהמקלדת. המחלקות קובעות את צורת הכפתור ואת אפקט הגל. המאפיין `selected` עוקב אחר המסנן הנוכחי ושני הצבעים מגיעים מלוח הצבעים של האפליקציה. תנו לשלושת הכפתורים אותו מזהה פעולה ו־`action_item` שונה לכל כפתור. הסצנה תקבל `ActionKind::ItemPress` עם הפריט שנבחר.

```rust src/artwork.rs
pub(crate) fn chip(key: u64, action: u64, item: u64, name: &str, selected: bool) -> Node {
    let background = if selected { VIOLET } else { PANEL };
    let foreground = if selected { INK } else { PAPER };
    view! {
        <Pressable class="justify-center rounded-full ripple" key={key} action={action}
            action_item={item} accessible_name={name} selected={selected}
            height={36.0} padding_xy={(11.0, 0.0)} background={background}>
            <Text text={name} font_size={13.0} color={foreground} bold={selected} />
        </Pressable>
    }
}
```

## סנכרנו בין הספירה לרשימה {#derived}

שמרו את האווירה שנבחרה במודל החלון. בבניית התצוגה קראו ל־`matching_tracks` עם הערך הזה. השתמשו בתוצאה לכרטיסים וגם לספירה בכותרת.

```rust src/lib.rs
fn mood_key(window: u64) -> String {
    format!("signal:{window}:mood")
}

fn mood(model: &Model, window: u64) -> Option<Mood> {
    match model.get(&mood_key(window)) {
        "focus" => Some(Mood::Focus),
        "unwind" => Some(Mood::Unwind),
        _ => None,
    }
}

fn set_mood(model: &mut Model, action: &Action) {
    let value = match action.item {
        Some(1) => "focus",
        Some(2) => "unwind",
        _ => "",
    };
    model.set(mood_key(action.window), value);
}

fn matching_tracks(mood: Option<Mood>, query: &str) -> impl Iterator<Item = &'static Track> {
    let query = query.trim().to_ascii_lowercase();
    TRACKS.iter().filter(move |track| {
        mood.is_none_or(|value| track.mood == value)
            && (track.title.to_ascii_lowercase().contains(&query)
                || track.artist.to_ascii_lowercase().contains(&query))
    })
}
```

נסו להפעיל את החלון עם `Unwind` מסומן. הגדירו ערך התחלתי במודל, או שנו את ברירת המחדל ב־`mood` ושמרו ערך מפורש ל־`All`. בפתיחה אמור להופיע כרטיס אחד. `All` עדיין אמור להציג שלושה.
