# 冰层帆布 FFCrate

API 和标准 —— 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `canvas::Program, Frame, Geometry` | 病媒/加拿大和现场状况 |
| `Cursor, canvas::Cache, Program::update` | GestureDetector、状态快照、显式请求更新 |

## 移植步骤

拆解 Program::draw / 更新,几何缓存和交互映射 。 将几何转换到矢量/ 坎瓦斯, 将边界连接到特定的视图端口 。

### Canvas 方案和层层

分离不可变的路径和油漆。对于交互式图形,请在模型中不断变换。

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

在调整大小和高DPI时比较节点的坐标.

[示例参考](/zh-hans/components/icon/)

### 居里器、缓存和无效

澄清画布中的坐标系统。 当数据变化时, 而不是光标移动时, 关闭模式 。

`gesture_detector.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

**检查修改**

检查命中测试并取消 Canvas 的外部.

[示例参考](/zh-hans/components/gesture-detector/)

## 验证结果

检查拖放和缩放光标、 调整大小、 重新绘制和缓存清除 。

## FFCrate 支持的功能

它的管道冰块和油漆后端仍然与API不兼容.

[FFCrate 文档](/zh-hans/api/#ffcrate-graphics) · [主要来源](https://docs.iced.rs/iced/widget/canvas/index.html)
