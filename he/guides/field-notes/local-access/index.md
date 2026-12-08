# נעלו את סביבת העבודה ובטלו את הנעילה

בנו מסך נעילה שבודק את תוצאת ביטול הנעילה לפני שחזור הטיוטה.

[רשת, קבצים וסקירה מקומית של גישה](/he/guides/field-notes/index.md)

## נסו קוד שגוי וקוד נכון {#try-the-access-flow}

הקלידו `0000` ובחרו `Unlock notes`. סביבת העבודה נשארת נעולה. הקלידו `2048` ונסו שוב. שמרו טיוטה, בחרו `Lock notes`, הסירו את הנעילה ובחרו `Restore draft`. טענו את הדף מחדש. הוא אמור לבקש שוב להסיר את הנעילה.

## בדקו את הנעילה לפני טיפול בפעולה {#put-the-guard-in-the-scene}

ה־JSX מציג שדה שהקלט בו מוסתר וכפתור לביטול הנעילה. כשסביבת העבודה נעולה, מטפל העדכון של הסצנה מקבל רק פעולות של מסך הנעילה. הבדיקה תחסום גם פעולה על הטיוטה שהגיעה מכפתור אחר או מקיצור מקלדת.

```rust src/lib.rs
fn locker(model: &Model, window: u64) -> Node {
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Notes locker" font_size={20.0} color={INK} bold={true} />
            <Text text="Use the lesson code 2048 to open the demo locker." color={MUTED} wrap={true} />
            <PinInput key={PIN} action={PIN} label="Lesson code" length={4} masked={true}
                value={read(model, window, "pin")} />
            <Button key={UNLOCK} action={UNLOCK} label="Unlock notes" variant={ButtonVariant::Primary} />
        </View>
    }
}
```

```rust src/lib.rs
fn unlock_demo(model: &mut Model, window: u64) {
    let allowed = read(model, window, "pin") == "2048";
    set(model, window, "pin", "");
    set(model, window, "unlocked", if allowed { "yes" } else { "" });
    set(
        model,
        window,
        "message",
        if allowed {
            "Locker opened."
        } else {
            "That code did not match."
        },
    );
}

fn lock(model: &mut Model, window: u64) {
    for field in ["pin", "unlocked", "draft", "message"] {
        set(model, window, field, "");
    }
}
```

## בקשו ממערכת ההפעלה לאמת את המשתמש {#use-device-verification-for-an-installed-app}

התצוגה המקדימה משתמשת בקוד בדיקה גלוי. באפליקציה מותקנת, קראו ל־`ffcrate::local_auth::Policy::DeviceOwner` במארח נתמך. התחילו את הבקשה מפעולת ממשק והמתינו לתוצאה לפני פתיחת סביבת העבודה. הגנו על קבצים רגישים באמצעות הגנת הנתונים של מערכת ההפעלה. [Apple LocalAuthentication](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

```sh
cargo run --locked --offline -p ffcrate-field-notes --features device-auth --example device-access
```

```rust src/device_access.rs
impl Workspace {
    fn verify(&self, model: &mut Model, commands: &mut Vec<WindowCommand>) {
        // The native prompt must be started by the UI thread.
        match local_auth::authenticate("Open your Field Notes workspace", Policy::DeviceOwner) {
            Ok(request) => {
                *self.0.lock().unwrap() = Some(request);
                model.set(ACCESS, "waiting");
                commands.push(WindowCommand::RunTask(ANSWER));
            }
            Err(error) => model.set(ACCESS, error.to_string()),
        }
    }
}

fn main() -> Result<(), String> {
    let pending = Pending::default();
    Application::new(Workspace(pending.clone()))
        .task(ANSWER, move || {
            let request = pending
                .lock()
                .unwrap()
                .take()
                .ok_or("Verification did not start")?;
            request.wait().map_err(|error| error.to_string())?;
            Ok(String::new())
        })
        .run(WindowSpec::new(
            "Field Notes · Device access",
            "/",
            430,
            225,
        ))
}
```

## היכנסו לחשבון בשרת {#keep-the-authentication-boundary-clear}

אימות מקומי בודק אם האדם מול המסך יכול להסיר את נעילת המכשיר. אם האפליקציה צריכה גם חשבון בשרת, השתמשו ב־AuthSession כדי להתחיל OAuth בדפדפן. השרת יאמת את ההפעלה לפני שיאפשר גישה לנתוני החשבון. [AuthSession](/he/api/#ffcrate-auth-session) · [OAuth לאפליקציות מקוריות](https://datatracker.ietf.org/doc/html/rfc8252)
