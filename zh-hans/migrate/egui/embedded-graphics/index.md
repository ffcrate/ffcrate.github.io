# 嵌入式绘图 → FFCrate

库 需要适配器

2026-12-04. 1,355 GitHub 恒星. [指标来源](https://github.com/embedded-graphics/embedded-graphics) (中文(简体) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | 向量/ 帆布、 硬件后端 |
| `Display, OriginDimensions, framebuffer` | 显示行 |

## 移植步骤

选择显示驱动程序, 并将绘图操作转换为 Canvas 执行。 以小屏幕开始, 并带有稳定的密钥, 并调整输入、 帧大小和内存 。

### 初级、 坐标和颜色

保存分辨率、 几何和比特格式。 最简单的图标可以用通用术语表达; 请检查显示中的输出兼容性 。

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

比较图的边缘和目标调色板上的α.

[示例参考](/zh-hans/components/icon/)

### 设备的框架、内存和适配器

确定驱动程序调用的框架格式和顺序。您将在更改其他用户界面前体验一个飞行员屏幕的交互作用。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

检查没有窗口主机的内存限制和输入.

## 验证结果

测量特定板上的内存、框架预算和输入响应时间。

## FFCrate 支持的功能

董事会和帧缓冲器需要自己的主机.

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
