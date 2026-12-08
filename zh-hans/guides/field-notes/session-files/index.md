# 保存并恢复草稿

把编辑过的笔记写入文件，重新加载后读回。

[网络、文件和本地访问概况](/zh-hans/guides/field-notes/index.md)

## 保存、重新加载、恢复 {#try-a-round-trip}

输入 `Check the east gate` 并选择 `Save draft`。重新加载页面或重置预览，编辑框会先显示为空。选择 `Restore draft`，确认笔记恢复。选择 `Remove draft` 删除文件。

## 编辑时把草稿保存在模型中 {#separate-the-editor-and-the-file}

多行 `Field` 通过 `value` 属性显示模型中的草稿。编辑会更新内存中的模型，恢复文件则会替换该值。保存时提交当前草稿的副本，等宿主写完再提示成功。示例在文件操作期间禁止输入，避免延迟的恢复结果覆盖刚输入的文本。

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

## 选择文件存储位置 {#choose-the-storage-scope}

文件属于此站点的来源和当前浏览器配置文件。测试重新加载时，使用相同的地址和配置文件。桌面应用可以通过 `ffcrate_files::File` 将草稿写到应用的数据目录。如果草稿格式改变，请保存格式版本，以便将来读取旧文件。解锁状态保留在内存中。[File System 规范](https://fs.spec.whatwg.org/) · [文件与存储](/zh-hans/libraries/storage-options/)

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

## 检查恢复的是哪一版草稿 {#test-recovery}

先在文件不存在时选择 `Restore draft`。然后保存一条笔记，修改文本，再选择 `Restore draft`。已保存的文本应替换未保存的编辑。删除文件，再确认恢复操作找不到草稿。
