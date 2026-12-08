# Markdown

在 RichDocument 与受支持的 Markdown 块及行内格式之间转换。

平台 - 跨所有平台的变换。 Canvas/ Wasm 中一个编辑器的例子 。

[Storybook 控制器](/playground/components/markdown/) · [内建实例](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn markdown(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Project Atlas**\n\nThe draft is ready."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());
    view! {
        <Column gap={10.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text document={document}/>
        </Column>
    }
}
```

## 方法

- `from_markdown`(`&str → RichDocument`)——阅读支持Markdown元素.
- `to_markdown`(`&self → String`)——保留便携式文字表示.

### 进口和出口

使用 Markdown 标题、列表、链接、分类和图像链接。 在示例中，源文本在下方的文件中改变。

### 文件存储

若要保留颜色、字号、嵌入组件或图像裁剪，请保存原始 RichDocument。导出 Markdown 可获得便于交换的文本。

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
