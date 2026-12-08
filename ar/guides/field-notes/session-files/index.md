# احفظ مسودة واستعدها

احفظ الملاحظة بعد تحريرها في ملف واقرأها بعد إعادة التحميل.

[الشبكة والملفات والعرض المحلي](/ar/guides/field-notes/index.md)

## احفظ ثم أعد التحميل واستعد المسودة {#try-a-round-trip}

اكتب `Check the east gate` واختر `Save draft`. أعد تحميل الصفحة أو اضبط المعاينة من جديد. يظهر المحرّر فارغًا. اختر `Restore draft` وتحقّق من عودة الملاحظة. اختر `Remove draft` لحذف الملف.

## أبقِ المسودة في النموذج أثناء التحرير {#separate-the-editor-and-the-file}

يعرض الحقل المتعدّد الأسطر `Field` مسودة النموذج من خلال الخاصية `value`. يغيّر التحرير النموذج في الذاكرة وتستبدل استعادة الملف قيمته. عند الحفظ، أرسل نسخة من المسودة الحالية وانتظر انتهاء الكتابة قبل عرض رسالة نجاح. يعطّل المثال التحرير أثناء عمليات الملفات كي لا تمحو استعادة متأخّرة ما كتبته للتو.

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

## اختر مكان تخزين الملف {#choose-the-storage-scope}

يرتبط الملف بأصل هذا الموقع وملف تعريف المتصفح. اختبر إعادة التحميل بالعنوان وملف التعريف نفسيهما. في تطبيق سطح مكتب، اكتب المسودة في مجلد بيانات التطبيق باستخدام `ffcrate_files::File`. إذا تغيّرت صيغة المسودة، فاحفظ رقم إصدار كي تستطيع النسخ اللاحقة قراءة الملف القديم. أبقِ قرار فتح القفل في الذاكرة. [مواصفة نظام الملفات](https://fs.spec.whatwg.org/) · [الملفات والتخزين](/ar/libraries/storage-options/)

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

## تحقّق من المسودة التي تُستعاد {#test-recovery}

اختر `Restore draft` في غياب الملف. ثم احفظ ملاحظة، وغيّر النص، واختر `Restore draft` مرة أخرى. يفترض أن يحل النص المحفوظ محل التعديلات غير المحفوظة. احذف الملف وتأكّد من أن محاولة الاستعادة التالية لا تجد مسودة.
