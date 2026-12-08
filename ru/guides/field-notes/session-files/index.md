# Сохраните и восстановите черновик

Запишите заметку в файл и прочитайте его после перезагрузки.

[Сеть, файлы и обзор локального доступа](/ru/guides/field-notes/index.md)

## Сохраните, перезагрузите, восстановите {#try-a-round-trip}

Введите `Check the east gate` и нажмите `Save draft`. Перезагрузите страницу или сбросьте превью. Редактор откроется пустым. Нажмите `Restore draft` и проверьте, что текст вернулся. `Remove draft` удаляет файл.

## Держите черновик в модели во время ввода {#separate-the-editor-and-the-file}

Многострочное поле `Field` выводит черновик из модели через свойство `value`. Ввод обновляет модель в памяти, а восстановление файла заменяет её значение. При сохранении отправьте копию черновика и покажите успех после того, как хост закончит запись. На время файловых операций в примере ввод отключён, чтобы запоздавшее восстановление не затёрло новый текст.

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

## Выберите место хранения файла {#choose-the-storage-scope}

Файл привязан к адресу сайта и профилю браузера. Проверяйте восстановление по тому же адресу в том же профиле. В настольном приложении сохраните черновик в каталог данных через `ffcrate_files::File`. Если формат черновика меняется, указывайте версию, чтобы новые сборки могли читать старые файлы. Состояние разблокировки оставьте в памяти. [Спецификация File System](https://fs.spec.whatwg.org/) · [Файлы и хранилище](/ru/libraries/storage-options/)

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

## Проверьте, какая версия черновика открывается {#test-recovery}

Нажмите `Restore draft`, пока файла нет. Затем сохраните заметку, измените текст и снова нажмите `Restore draft`. Сохранённый текст должен заменить несохранённые правки. Удалите файл и проверьте, что при следующем восстановлении черновика нет.
