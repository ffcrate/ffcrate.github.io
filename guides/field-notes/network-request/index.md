# Download a file and verify its contents

Start an HTTP download from a button and display the file after the host verifies its digest.

[Network, files and local access overview](/guides/field-notes/index.md)

## Try the download {#try-the-request}

Choose `Fetch field brief`. On the first run, the preview fetches the text file from this site. Look for a request ending in `field-brief.txt` in the browser's Network tab. When the transfer and digest check finish, the text appears in the preview. On a later visit, the same browser profile can reuse the verified file.

## Send the request and wait for the reply {#send-a-command-from-a-press}

The button's `action` identifies the press in `Scene::update`. Mark the request as pending and push a `WindowCommand::System`. The host downloads the file asynchronously and returns an action with the result. While it runs, disable the button to prevent a duplicate request.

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

## Read the verified result {#read-the-verified-result}

Enqueue the download with an ID, the expected SHA-256 digest and a byte limit. Ask the host to advance the transfer when it reports `Queued`. A `Complete` reply identifies the saved file. Read it as a browser blob and display the UTF-8 text after checking that you have all the bytes. If you replace the example file, change the digest and use a new transfer ID.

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

## Handle failure {#handle-failure}

Clear the pending state and show the error if the connection drops, the server rejects the request or the digest differs. Network status can help explain a failure. The request's own reply tells you whether the file is ready. [Network API](/api/#ffcrate-network) · [Storage options](/libraries/storage-options/)
