# نزّل ملفًا وتحقّق من محتواه

ابدأ تنزيلًا عبر HTTP بزر، واعرض الملف بعد أن يتحقّق المضيف من بصمته.

[الشبكة والملفات والعرض المحلي](/ar/guides/field-notes/index.md)

## جرّب التنزيل {#try-the-request}

اختر `Fetch field brief`. في التشغيل الأول، تجلب المعاينة الملف النصي من هذا الموقع. ابحث في تبويب الشبكة في أدوات المتصفح عن طلب ينتهي مساره بـ `field-brief.txt`. يظهر النص بعد اكتمال التنزيل والتحقّق من البصمة. في زيارة لاحقة، يمكن لملف تعريف المتصفح نفسه استخدام الملف الذي تم التحقّق منه.

## أرسل الطلب وانتظر الرد {#send-a-command-from-a-press}

يحدّد `action` الخاص بالزر الضغطة في `Scene::update`. ضع علامة تفيد بأن الطلب قيد التنفيذ، وأضف `WindowCommand::System`. ينزّل المضيف الملف بصورة غير متزامنة ويعيد إجراءً يحمل النتيجة. عطّل الزر إلى أن يصل الرد كي لا يبدأ طلب ثانٍ.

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

## اقرأ الملف بعد التحقّق {#read-the-verified-result}

أضف التنزيل إلى الطابور مع معرّف وبصمة SHA-256 متوقّعة وحد أقصى للبايتات. اطلب من المضيف متابعة النقل حين يبلغ عن `Queued`. يشير الرد `Complete` إلى الملف المحفوظ. اقرأه بصيغة Blob في المتصفح واعرض نص UTF-8 بعد التأكّد من استلام جميع البايتات. إذا استبدلت ملف المثال، فحدّث البصمة واستخدم معرّف تنزيل جديدًا.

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

## تعامل مع فشل التنزيل {#handle-failure}

امسح حالة الانتظار وأظهر الخطأ عند انقطاع الاتصال أو رفض الخادم أو اختلاف البصمة. قد تساعد حالة الشبكة في تشخيص السبب. يبيّن الرد على الطلب ما إذا كان الملف جاهزًا. [شبكة API](/ar/api/#ffcrate-network) · [خيارات التخزين](/ar/libraries/storage-options/)
