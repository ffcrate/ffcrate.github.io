# 反应原生 Skia → FFCrate

· 部分报道

8,799颗GitHub恒星,位于2026-12-04. [指标来源](https://github.com/wcandillon/react-native-skia)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | 渲染命令、 后滴Blur、 GPU 适配器 |

## 移植步骤

将 Canvas 分解为 Path, 图像, 文本, 剪辑和组成 。 将简单的几何学翻译为 Vector/ Canvas, 在 ffcrate-graphics 和特定的后端检查阴影 。

### 几何、文本和画布

将图像拆解成简单的几何,图像,和文本. 矢量图标可以被放入矢量或打字字体.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**检查修改**

将图像与另一个DPI和字体比例比较.

[示例参考](/zh-hans/components/icon/)

### 剪接、过滤和遮蔽

对于内置模糊,请检查重划的边界和成本. Runtime Shadower 传输到支持的后端或离开GPU适配器.

`backdrop_blur.rs`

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

**检查修改**

拍摄滚动镜头并比较效果的极限.

[示例参考](/zh-hans/components/backdrop-blur/)

## 验证结果

请检查不同DPI,色彩描述,文本比例和框架预算的基准.

## FFCrate 支持的功能

不提供完整的Skia API,SVG效果和跨平台运行时间遮蔽器.

[FFCrate 文档](/zh-hans/api/#ffcrate-graphics) · [主要来源](https://github.com/Shopify/react-native-skia)
