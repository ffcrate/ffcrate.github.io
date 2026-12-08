# שמרו ושחזרו טיוטה

שמרו הערה ערוכה לקובץ וקראו אותה מחדש אחרי טעינה.

[רשת, קבצים וסקירה מקומית של גישה](/he/guides/field-notes/index.md)

## שמרו, טענו מחדש ושחזרו {#try-a-round-trip}

הקלידו `Check the east gate` ובחרו `Save draft`. טענו את הדף מחדש או אפסו את התצוגה המקדימה. העורך ייפתח ריק. בחרו `Restore draft` ובדקו שההערה חוזרת. `Remove draft` מוחק את הקובץ.

## שמרו את הטיוטה במודל בזמן העריכה {#separate-the-editor-and-the-file}

השדה הרב־שורי `Field` מציג את הטיוטה שבמודל דרך המאפיין `value`. עריכה מעדכנת את המודל בזיכרון ושחזור מקובץ מחליף את הערך. בשמירה, שלחו עותק של הטיוטה הנוכחית והמתינו שהמארח יסיים לכתוב לפני שתציגו אישור. הדוגמה חוסמת עריכה בזמן פעולות קובץ כדי ששחזור מאוחר לא ימחק טקסט שהקלדתם עכשיו.

```rust src/lib.rs
fn session(model: &Model, window: u64, busy: bool, can_lock: bool) -> Node {
    let lock_button = can_lock
        .then(|| view! { <Button key={LOCK} action={LOCK} label="Lock notes" enabled={!busy} /> });
    let actions = view! {
        <Row class="flex-wrap items-center gap-2">
            <Button key={SAVE} action={SAVE} label="Save draft" variant={ButtonVariant::Primary}
                enabled={!busy && !read(model, window, "draft").is_empty()} />
            <Button key={RESTORE} action={RESTORE} label="Restore draft" enabled={!busy} />
            <Button key={CLEAR} action={CLEAR} label="Remove draft" enabled={!busy} />
            {lock_button}
        </Row>
    };
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Session draft" font_size={20.0} color={INK} bold={true} />
            <Field key={EDIT} action={EDIT} label="Crossing notes" multiline={true}
                value={read(model, window, "draft")} placeholder="Note any changes on the route" enabled={!busy} />
            {actions}
        </View>
    }
}
```

## בחרו איפה לשמור את הקובץ {#choose-the-storage-scope}

הקובץ שייך למקור האתר ולפרופיל הדפדפן הנוכחי. השתמשו באותה כתובת ובאותו פרופיל בבדיקת טעינה מחדש. באפליקציית מחשב, כתבו את הטיוטה לתיקיית הנתונים שלה באמצעות `ffcrate_files::File`. אם פורמט הטיוטה משתנה, שמרו מספר גרסה כדי שגרסאות עתידיות יוכלו לקרוא קבצים ישנים. שמרו את החלטת ביטול הנעילה בזיכרון. [מפרט מערכת הקבצים](https://fs.spec.whatwg.org/) · [קבצים ואחסון](/he/libraries/storage-options/)

```rust src/lib.rs
fn session_file(lesson: FieldLesson) -> BrowserFile {
    let name = match lesson {
        FieldLesson::Authorization => "ffcrate-course-private-draft-v1.txt",
        _ => "ffcrate-course-draft-v1.txt",
    };
    BrowserFile::new(name).expect("a plain file name")
}

fn saved_draft(lesson: FieldLesson, action: u64, draft: &str) -> Option<Request> {
    let file = session_file(lesson);
    match action {
        SAVE => file.write(DRAFT_WRITTEN, draft.as_bytes()),
        RESTORE => Some(file.read(DRAFT_READ)),
        CLEAR => Some(file.delete(DRAFT_REMOVED)),
        _ => None,
    }
}
```

## בדקו איזו טיוטה משוחזרת {#test-recovery}

בחרו `Restore draft` כשאין קובץ. לאחר מכן שמרו הערה, שנו את הטקסט ובחרו שוב `Restore draft`. הטקסט השמור אמור להחליף שינויים שלא נשמרו. מחקו את הקובץ ובדקו שבניסיון השחזור הבא לא תימצא טיוטה.
