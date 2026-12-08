# Skeleton

内容加载时先预留它将占用的位置。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/skeleton/) · [内建实例](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## 示例

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## 方法

- `height / width`(`f32`)——未来元素的封顶大小.
- `radius`(`f32`)——圆形,为圆形盖,设置等宽度和高度.

### 保存尺寸

将插槽分布在标题、文本和图像的相同地点，请在示例中关闭下载并检查插槽如何通过内容进行更换。

### 动画与 Semantika

原始和网页图标考虑减少流量的偏好. 下载状态可以通过文本在区域附近宣布. 隐藏的隐藏本身隐藏在 DOM 可用性树上。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
