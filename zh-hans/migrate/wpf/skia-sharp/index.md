# SkiaSharp — FFCrate (法语).

库 需要适配器

5,654 GitHub星等为2026-12-04. [指标来源](https://github.com/mono/SkiaSharp) ⁇ ⁇ ⁇ .

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | 矢量、节点、内置图形 |
| `SKSurface, shaders, ClipPath` | Canvas 或单独的 GPU 适配器 |

## 移植步骤

转换 SKCanvas 原始命令,设定资源准备和像素基准,将复杂效果和GPU遮蔽剂置于单独测试的表面后面.

### SKCanvas、油漆和文本

将静态路径、颜色和文字分开。将矢量几何转换成部分,保留坐标系统。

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

比较两个DPI的外观.

[示例参考](/zh-hans/components/icon/)

### 表面、过滤器和剪辑

对于复杂的剪辑和过滤器,请描述最小的可能性。使用匹配其脚本中的内置模糊度 。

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

检查层边缘的透明性和棱角.

[示例参考](/zh-hans/components/backdrop-blur/)

## 验证结果

检查模糊/ clipping, 文本度量衡, P3/ sRGB, 导出和内存 。

## FFCrate 支持的功能

在Canvas FFCrate中不重复使用光栅和SkiaSharp效应.

[FFCrate 文档](/zh-hans/api/#ffcrate-graphics) · [主要来源](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
