# اقفل مساحة العمل وافتحها

أنشئ شاشة قفل تتحقّق من نتيجة فتح القفل قبل السماح باستعادة المسودة.

[الشبكة والملفات والعرض المحلي](/ar/guides/field-notes/index.md)

## جرّب رمزًا خاطئًا ثم الرمز الصحيح {#try-the-access-flow}

أدخل `0000` واختر `Unlock notes`. تظل مساحة العمل مقفلة. أدخل `2048` وحاول من جديد. احفظ مسودة واختر `Lock notes`، ثم افتح القفل واختر `Restore draft`. أعد تحميل الصفحة. يفترض أن يُطلب منك فتح القفل مرة أخرى.

## تحقّق من القفل قبل معالجة الإجراء {#put-the-guard-in-the-scene}

تعرض واجهة JSX حقلًا مخفيّ الأحرف وزرًا لفتح القفل. أثناء القفل، اقبل في معالج المشهد إجراءات شاشة القفل فقط. يمنع هذا التحقّق أيضًا أي إجراء يتعلق بالمسودة يصل من عنصر آخر أو من اختصار.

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

## اطلب من النظام التحقّق من المستخدم {#use-device-verification-for-an-installed-app}

تستخدم المعاينة رمز اختبار معلنًا. في تطبيق مثبّت على مضيف مدعوم، اطلب `ffcrate::local_auth::Policy::DeviceOwner`. ابدأ الطلب من إجراء في الواجهة وانتظر نجاحه قبل فتح مساحة العمل. استخدم حماية البيانات في نظام التشغيل للملفات الحسّاسة. [Apple Local Authentication](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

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

## سجّل الدخول إلى حساب على الخادم {#keep-the-authentication-boundary-clear}

يتحقّق الجهاز مما إذا كان الشخص أمام الشاشة يستطيع فتح قفله. إذا احتاج التطبيق إلى حساب على الخادم أيضًا، فاستخدم AuthSession لبدء OAuth في المتصفح. يتحقّق الخادم من الجلسة قبل إتاحة بيانات الحساب. [AuthSession](/ar/api/#ffcrate-auth-session) · [OAuth للتطبيقات الأصلية](https://datatracker.ietf.org/doc/html/rfc8252)
