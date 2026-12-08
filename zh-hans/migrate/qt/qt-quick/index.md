# Qt 快速 / QML → FFCrate

UI-tulkit − 部分涂层

301颗恒星 GitHub → Qt 声明于 2026-12-04. [指标来源](https://github.com/qt/qtdeclarative)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Item, Rectangle, anchors, property` | 视图、参数和作用 |
| `State, Transition, NumberAnimation` | 运动和Pose/Timing参数 |

## 移植步骤

在 Scene 和 过渡中重写属性、 信号和时间线。 对于属性绑定, 计算图像中的值, 现有的 Qt 堆肥器会留作隔热表面 。

### 组件、装订和锚

将维度和属性转移至清晰的 Rust 输入。 将 Anchor 依赖性替换为图案的布局, 其中几何学通过测试得到确认 。

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**检查修改**

更改宽度,将绑定值与右侧边框进行比较.

[示例参考](/zh-hans/libraries/layout/)

### 国家、过渡和行为

写下您的进入状态和姿态, 以及您改变目标时会发生什么。 对于一个复杂的时段, 请选择一些过渡 。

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

在动画的中间,改变目标并比较结果.

[示例参考](/zh-hans/libraries/animation/)

## 验证结果

检查过渡速度和逆向,QML布局尺寸,多触摸,IME和焦点.

## FFCrate 支持的功能

QML 解释器和 QWidget 不属于 FFCrate 。

[FFCrate 文档](/zh-hans/libraries/animation/) · [主要来源](https://doc.qt.io/qt-6/qtquick-index.html)
