# TextArea

编辑多行文本，编辑框在上限内增高，超出的文本在框内滚动。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/text-area/) · [内建实例](/playground/embed/components/text-area/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let comment = use_state(String::new);
    let edit = on(ActionKind::Change, |e| comment.set(e, e.action.value.clone()));
    view! { <TextArea key={edit} action={edit} height={120.0} text={comment.get().as_str()}/> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

## 方法

- `height`(`f32`)——多线区域初始高度.
- `text / document`(`String / RichDocument`)——普通或格式化的初始内容.
- `action`(`u64`)——按键更新编辑器的行和事件.

### 长篇介绍

选择 TextArea 为多期评论更新通过`Change`保存值。 在表格中，使用单独的发送按钮，以便 Enter 保持新行。

### 格式化剧本

在 Canvas 或原生场景中，通过 `RichDocument` 提供带格式、链接和行内对象的文本。DOM 文本区使用 HTML textarea。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
