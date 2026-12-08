# Save and restore a draft

Save an edited note to a file and read it back after a reload.

[Network, files and local access overview](/guides/field-notes/index.md)

## Save, reload and restore {#try-a-round-trip}

Type `Check the east gate` and choose `Save draft`. Reload this page or reset the preview. The editor starts empty. Choose `Restore draft` and check that your note comes back. Choose `Remove draft` to delete the file.

## Keep the draft in the model while editing {#separate-the-editor-and-the-file}

The multiline `Field` displays the model's draft through its `value` property. A change updates the model in memory, and restoring a file replaces that value. When saving, send a copy of the current draft and wait for the host to finish writing before showing success. The example disables edits during file operations so a late restore cannot overwrite anything you just typed.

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

## Choose where to store the file {#choose-the-storage-scope}

The file belongs to this site's origin and browser profile. Use the same address and profile when testing a reload. For a desktop app, put the draft in its data directory with `ffcrate_files::File`. If you change the draft format, store a version so future releases can read the old file. Keep the unlock decision in memory. [File System specification](https://fs.spec.whatwg.org/) · [Files and storage](/libraries/storage-options/)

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

## Check which draft is restored {#test-recovery}

Choose `Restore draft` with no file present. Then save a note, type something else and choose `Restore draft` again. The saved text should replace your unsaved edits. Delete the file and confirm that the next restore finds no draft.
