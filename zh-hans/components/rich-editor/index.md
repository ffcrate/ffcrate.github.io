# RichDocument 编辑器

在原生文本字段中编辑格式文本和行内对象。

平台为macOS,Windows和Canvas/Wasm.

[Storybook 控制器](/playground/components/rich-editor/) · [内建实例](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## 示例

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

## 方法

- `span`(`(text, TextStyle)`)——带有颜色,大小和格式的碎片.
- `image / widget`(`InlineImage / (Node, Size and text)`)——一行内的图像或任意节点.
- `Node::document`(`RichDocument`)——将文档附加到输入字段或文本节点.

### 文本和 Inline 对象

将文件传输到编辑器中，通常和格式化碎片`InlineImage`保存尺寸、折叠模式和切割区域`widget`输入节点并描述其大小和签名。

### 清理和保存

保存照片`RichChange`与报告数据一起，命令`RichCommand`用于分配和编辑文档。

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
