# הורידו קובץ ואמתו את תוכנו

התחילו הורדת HTTP בלחיצה על כפתור והציגו את הקובץ אחרי שהמארח מאמת את הגיבוב שלו.

[רשת, קבצים וסקירה מקומית של גישה](/he/guides/field-notes/index.md)

## נסו להוריד את הקובץ {#try-the-request}

בחרו `Fetch field brief`. בהרצה הראשונה התצוגה המקדימה מורידה את קובץ הטקסט מהאתר הזה. בלשונית הרשת בכלי הפיתוח חפשו בקשה שהנתיב שלה מסתיים ב־`field-brief.txt`. הטקסט יופיע בתום ההורדה ובדיקת הגיבוב. בביקור נוסף, אותו פרופיל דפדפן יכול להשתמש בקובץ המאומת.

## שלחו את הבקשה והמתינו לתשובה {#send-a-command-from-a-press}

המאפיין `action` של הכפתור מזהה את הלחיצה ב־`Scene::update`. סמנו שהבקשה מתבצעת ודחפו `WindowCommand::System`. המארח יוריד את הקובץ באופן אסינכרוני ויחזיר פעולה עם התוצאה. השביתו את הכפתור בזמן ההורדה כדי למנוע בקשה כפולה.

```rust src/lib.rs
fn network(model: &Model, window: u64, busy: bool) -> Node {
    let brief = read(model, window, "brief");
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Latest field brief" font_size={20.0} color={INK} bold={true} />
            <Text text={if brief.is_empty() { "Download the brief for the next crossing." } else { brief }}
                wrap={true} font_size={14.0} color={MUTED} />
            <Button key={FETCH} action={FETCH} enabled={!busy} variant={ButtonVariant::Primary}
                label={if busy { "Fetching…" } else { "Fetch field brief" }} />
        </View>
    }
}
```

## קראו את הקובץ המאומת {#read-the-verified-result}

הוסיפו את ההורדה לתור עם מזהה, גיבוב SHA-256 צפוי ומגבלת בתים. בקשו מהמארח לקדם את ההעברה כשהוא מדווח על `Queued`. תשובת `Complete` מזהה את הקובץ שנשמר. קראו אותו כ־Blob והציגו את טקסט ה־UTF-8 אחרי בדיקה שכל הבתים התקבלו. אם החלפתם את קובץ הדוגמה, עדכנו את הגיבוב והשתמשו במזהה הורדה חדש.

```rust src/lib.rs
fn start_download() -> Request {
    let download = Download::new(
        BRIEF_ID,
        "/assets/field-notes/field-brief.txt",
        "field-brief.txt",
        BRIEF_SHA256,
        BRIEF_LIMIT as u64,
    )
    .expect("valid course download");
    queue().enqueue(QUEUED, &download)
}

fn queue() -> Client {
    Client::new("ffcrate-field-brief-v1").expect("valid course namespace")
}

fn next_download(reply: &Reply) -> Option<Request> {
    let progress = Progress::from_reply(reply)?;
    match progress.state {
        State::Queued => Some(queue().control(ADVANCED, BRIEF_ID, Control::Advance)),
        State::Complete => BrowserBlob::read(BRIEF_READ, &progress.locator?, 0, BRIEF_LIMIT),
        _ => None,
    }
}
```

## טפלו בכשל {#handle-failure}

נקו את מצב ההמתנה והציגו את השגיאה אם החיבור נותק, השרת דחה את הבקשה או שהגיבוב שונה. מצב הרשת יכול לעזור להבין את הכשל. התשובה לבקשה עצמה קובעת אם הקובץ מוכן. [API](/he/api/#ffcrate-network) · [אפשרויות אחסון](/he/libraries/storage-options/)
