# 反应原生 Render HTML → FFCrate

· 部分报道

3,653 GitHub星等为2026-12-04. [指标来源](https://github.com/meliorence/react-native-render-html).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html 和链接政策 |
| `custom HTMLElementModel, renderers, images` | RichDocument、图像和适配器节点 |

## 移植步骤

单独的 HTML 源、 允许的属性、 链接和自定义渲染器。 通过 ffcrate-html 移动支持 HTML 。 对于复杂的页面, 请使用 WebView 或显式节点 。

### HTML 和安全链接

为外部链接设置一个标记子集和一个适配器。 HTML 样式导致一个支持的外观, 并记住主机 。

`rich_editor.rs`

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

**检查修改**

检查未知项目的标题、 列表和处理。

[示例参考](/zh-hans/components/rich-editor/)

### 内置图像和自定义渲染器

从标记中选择图像资源, 并调整大小和适合。 对于自定义渲染器, 请描述语义和倒置 。

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**检查修改**

检查图像周围的不可用资源和长文本.

[示例参考](/zh-hans/components/image/)

## 验证结果

检查长文本,列表,链接处理,意外属性,以及RTL.

## FFCrate 支持的功能

浏览器 CSS 模型和自定义渲染器 React Industrial 注册不会自动重现.

[FFCrate 文档](/zh-hans/api/#ffcrate-html) · [主要来源](https://meliorence.github.io/react-native-render-html/)
