# הוסיפו חיפוש לקטלוג

שמרו את שאילתת החיפוש במצב המסך וסננו גם לפי השאילתה וגם לפי האווירה שנבחרה.

[סקירה מהירה](/he/guides/start/index.md)

## חפשו לפי שם או אמן {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- search
```

הקלידו `current` כדי למצוא את Glass Tide לפי שם האמן. כשהטקסט עדיין בשדה, בחרו `Focus`. הקטלוג אמור להציג שאין תוצאות. נקו את השדה כדי לראות שוב את שני המיקסים של Focus.

## קראו ועדכנו את השאילתה {#state}

Use the short `use_state` ו `on` calls inside `#[component]`. The `query` binding gives this screen its state key. The field displays the current value. In the `Change` handler, use `HookEvent` to store the edited text. The next view reads that text and the selected mood before filtering the catalog.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

## השתמשו באותו מפתח לציור ולטיפול באירוע {#scope}

העבירו את אותו מפתח תחום ל־`Scope::render` ול־`Scope::dispatch`. כך המטפל יעדכן את אותו תא שממנו השדה קורא. בשיעור הבא המפתח יגיע מרשומת הניווט ויישאר זהה כשתפתחו מיקס ותחזרו.

סננו את שלוש הרשומות ישירות בתצוגה. בקטלוג גדול יותר מדדו תחילה את עלות הסינון לפני שתוסיפו `use_memo`. [מדינה ואפקטים](/he/guides/hooks/) · [כל ה־Hooks](/he/libraries/hooks/#api)

## הוסיפו חיפוש בתיאור {#exercise}

כללו את תיאור המיקס ב־`matching_tracks`. חפשו `desert`. Relay at Dusk אמור להופיע כי המילה מופיעה בתיאור שלו.
