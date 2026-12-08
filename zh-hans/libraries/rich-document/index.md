# 文档与 Markdown

在原生宿主中编辑格式文本和行内图像，导入或导出受支持的 Markdown 语法。

平台 — macOS → Windows.

`RichDocument` 保存格式、图像和行内对象。原生编辑器支持选区和撤销。

Markdown 转换覆盖标题、列表、链接、代码和图像。浏览器宿主显示文本投影，所见即所得编辑由原生编辑器提供。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

打开 Rich Text 编辑格式和 Markdown 进口和出口。

## JSX

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={11.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} document={document}/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} text={document.plain_text()}/>
        </Column>
    }
}
```

## Rust API

### 文件和 Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) 格式化片段和内含元素的序列.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) 创建来自支持的Markdown的文档.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) 将文档转换为Markdown 。
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) 碎片的形状,颜色和大小.

### 编辑和投资

- [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) 关于分配,格式化和历史的操作.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) - 内建图像,尺寸,裁剪和适配.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) - 原图像叶中的矩形修剪.

## 限制

- SemanticDOM - 主持人发布文本投影. 使用编辑前 Canvas 随机配置和内置视图在出口时有限制 Markdown 。
