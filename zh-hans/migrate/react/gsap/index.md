# GSAP — FFCrate (英语).

· 部分报道

31,767 GitHub 星等为2026-12-04. [指标来源](https://github.com/greensock/GSAP).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | 阶段的先后顺序 |
| `context.revert, ScrollTrigger, matchMedia` | 卷轴、 视图、 生命周期效果 |

## 移植步骤

将时间缩短到密钥框架、 重复和时间抵消。 用明确的坐标替换 DOM 测量。 ScrollTrigger 地块匹配视图和滚动事件 。

### 时间线, 从 To 和管理

将时间线分解为姿态和延迟。请指定在取消或反转时如何计算起始。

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

在中间重启过渡,并确保其持续.

[示例参考](/zh-hans/libraries/animation/)

### 滚动拖动和清理

将进度链接到实际的抵消。 卸载和改变条件时订阅和动画清晰。

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**检查修改**

向下滚动,调整大小并返回到您先前的位置.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

比较在同一个时间线上与减速运动的搜索,反向,完成回调和帧.

## FFCrate 支持的功能

JS插件GSAP和DOM卷轴触发器需要单独传输.

[FFCrate 文档](/zh-hans/libraries/animation/) · [主要来源](https://gsap.com/docs/v3/)
