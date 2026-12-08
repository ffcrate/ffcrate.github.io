# Image

将图像放入框内，选择要显示的区域。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/image/) · [内建实例](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## 示例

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

## 方法

- `src` (`impl Into<String>`) — 图像路径.
- `fit`(`ImageFit`)——适用于分配大小的规则.
- `width / height`(`f32`)——绘制图像的边界.

### 登录或填写

在交互示例中对比 `Contain` 和 `Cover`。前者完整显示图像，后者填满区域并在需要时裁剪。`Stretch` 独立缩放宽度和高度。

### 资源与替代文本

将路径转移到主机可用的资源。 要查看内容图像，请添加`accessible_name`以获得 DOM 的 alt 值. 在线图像的可见部分区域将通过`InlineImage::crop`设置。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
