# Backdrop blur

模糊半透明面板后方的内容。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/backdrop-blur/) · [内建实例](/playground/embed/components/backdrop-blur/)

## JSX

```rust
use ffcrate::{Color, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, image: Node) -> Node {
    view! { <Stack height={125.0}>
        {image}
        <Column backdrop_blur={10.0} background={Color::rgba(34, 54, 76, 120)} padding={12.0}>
            <Text text="Updated"/>
        </Column>
    </Stack> }
}
```

## 示例

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

## 方法

- `backdrop_blur`(`f32`)——逻辑像素中的取样半径.
- `background`(`Color`)——层在模糊背景上的阴影.
- `radius`(`f32`)——面板边界的圆形.

### 半透明层

将节点放在背景图像后 Stack。 辐射影响节点背后的背景. 半透明`background`在清洗上保持签名可读性。

### 舞台上的检查

改变一个例子中的射线，并比较图像细节的面板。 原始和 Canvas 的雷德使用已经绘制的像素，而 DOM 使用背景过滤器。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.backdrop_blur)
