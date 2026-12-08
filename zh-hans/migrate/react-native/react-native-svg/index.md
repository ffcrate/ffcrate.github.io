# 反应-内置-svg → FFCrate

· 部分报道

8,020 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/software-mansion/react-native-svg) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Svg, Path, Circle, viewBox` | 矢量/ 盘片或打入的图标 |
| `Defs, ClipPath, Mask, Animated Svg` | 矢量资源、运动或倒置 |

## 移植步骤

可拆分视图Box,路径,中键,填充,剪辑和梯度. 通过Icon Studio将象形图翻译,简单的动画几何到矢量,并检查静态复合图作为资源.

### 几何、标记和维度

将坐标带入目标视图框,将语义角色的颜色,简单的格言可以以字体收集.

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

用两个大小比较界限和颜色.

[示例参考](/zh-hans/components/icon/)

### 遮盖、梯度和动画

以动画方式对节点或轨迹进行动态转换。对于口罩和滤波器,必要时确认渲染能力,离开资源光栅。

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**检查修改**

比较改变主题后的面具边缘和行为.

[示例参考](/zh-hans/libraries/animation/)

## 验证结果

比较大小和填充规则,嵌入式转换和两个DPI上的帧.

## FFCrate 支持的功能

FFCrate不在每个本地主机上导入完整的SVG场景图.

[FFCrate 文档](/zh-hans/api/#ffcrate-graphics) · [主要来源](https://github.com/software-mansion/react-native-svg)
