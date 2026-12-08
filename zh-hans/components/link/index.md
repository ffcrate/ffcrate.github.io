# Link

用具有 HTML 链接语义的控件打开页面或资源。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/link/) · [内建实例](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## 示例

```rust
use ffcrate::{Align, BuiltinIcon, ColorRole, IconSize, Node, WindowCommand, component, hooks::Scope, view};

#[component]
fn link(cx: &mut Scope<'_>) -> Node {
    let open = on_press(|e| {
        e.commands
            .push(WindowCommand::OpenBrowser("/guides/start/".into()))
    });
    view! {
        <Column align={Align::Center}>
            <Link key={open} action={open} href="/guides/start/">
                <Row align={Align::Center} gap={4.0}>
                    <Text text="The launch guide" color_role={ColorRole::Accent}/>
                    {BuiltinIcon::ExternalLink.render(IconSize::Xs).color_role(ColorRole::Accent)}
                </Row>
            </Link>
        </Column>
    }
}
```

## 方法

- `href`(`impl Into<String>`)——相对路径或绝对HTTP(S)地址.
- `text / accessible_name`(`impl Into<String>`)——以纯文本或可访问名称指定一个引用.

### 任命地址

选择一个链接，以便转到文档或页面. 使用文本，从那里理解转移的地址. 目前屏幕上的命令将适合 Button。

### 路由

一个 Semantic Web Renderer 将链接从`href`中移除。主机 Storybook 在其路线上捕获常规过渡，而外部地址则留在浏览器上。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
