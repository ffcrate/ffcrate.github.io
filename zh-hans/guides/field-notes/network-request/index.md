# 下载文件并验证内容

通过按钮发起 HTTP 下载，宿主验证文件摘要后再显示内容。

[网络、文件和本地访问概况](/zh-hans/guides/field-notes/index.md)

## 试用下载功能 {#try-the-request}

选择 `Fetch field brief`。首次运行时，预览会从此站点下载文本文件。打开浏览器开发者工具的网络面板，查找路径以 `field-brief.txt` 结尾的请求。下载和摘要校验完成后，预览中会显示文本。下次访问时，同一浏览器配置文件可以复用已验证的文件。

## 发送请求并等待响应 {#send-a-command-from-a-press}

按钮的 `action` 让 `Scene::update` 识别这次按下操作。将请求标记为进行中并加入 `WindowCommand::System`。宿主异步下载文件，再通过操作返回结果。此期间禁用按钮可以防止重复请求。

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

## 读取已验证的文件 {#read-the-verified-result}

将下载加入队列，传入下载 ID、预期的 SHA-256 摘要和字节数上限。宿主报告 `Queued` 时，让它继续传输。`Complete` 响应标明保存后的文件。通过浏览器 Blob 读取文件，确认所有字节都已返回再显示 UTF-8 文本。替换示例文件时，请更新摘要并使用新的下载 ID。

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

## 处理下载失败 {#handle-failure}

如果连接中断、服务器拒绝请求或摘要不匹配，清除进行中状态并显示错误。网络状态有助于诊断失败原因。文件是否已就绪，由请求的响应决定。[网络 API](/zh-hans/api/#ffcrate-network) · [存储选项](/zh-hans/libraries/storage-options/)
