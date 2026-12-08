# Text

用布局需要的字体和换行方式显示标签、段落或标题。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/text/) · [内建实例](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## 示例

```rust
use ffcrate::{Node, hooks::Scope, view};

fn text(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column gap={7.0}>
            <Heading level={2} text="Project summary" font_size={22.0} bold/>
            <Text text="Recent updates and activity by project" wrap/>
        </Column>
    }
}
```

## 方法

- `text`(`impl Into<String>`)——文本内容.
- `font / font_size / bold`(`String / f32 / bool`)——头像,大小和饱和度.
- `wrap`(`bool`)——将文本按照节点的宽度分为数行.

### 图形

使用`heading(level)`为文档标题和`label()`为常规文本`font_size`、`bold`和`color_role`管理绘图，无论 HTML 的文学。

### 长签名

点击`wrap(true)`并给父母一个有限的宽度，选择颜色的意义角色，以便签名在主题更换时保持所需的对比。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
