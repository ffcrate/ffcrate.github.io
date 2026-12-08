# Stack

将子节点叠放，例如把文字放在图像上方。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/stack/) · [内建实例](/playground/embed/components/stack/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, artwork: Node, label: Node) -> Node {
    view! {
        <Stack height={168.0}>
            {artwork}
            {label}
        </Stack>
    }
}
```

## 示例

```rust
use ffcrate::{Align, ColorRole, ImageFit, Node, hooks::Scope, view};

fn stack(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Stack height={140.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column padding={12.0} align={Align::Start}>
                <Text text="Project Atlas" padding={8.0} radius={8.0} background_role={ColorRole::Surface}/>
            </Column>
        </Stack>
    }
}
```

## 方法

- `child / children`(`Node / collection Node`)——将层层从下部添加到顶部.
- `width / height`(`f32`)——逻辑像素中可用的叠加区域.

### 绘画的顺序

将图像放在第一位，信息面板放在第二个子节点上，后节点在早节点上画。

### 地方税收

尺寸 Stack 可以通过`width`和`height`设置。 要在整个场景上按钮上固定的层，请使用 Popup。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
