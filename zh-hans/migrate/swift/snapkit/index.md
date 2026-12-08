# SnapKit – FFCrate (英语).

· 部分报道

20,345 GitHub星等为2026-12-04. [指标来源](https://github.com/SnapKit/SnapKit).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `makeConstraints, edges, priority` | 视图、网格、粘贴、尺寸 |
| `updateConstraints, remakeConstraints` | 大小射击, 查看道具 |

## 移植步骤

转换 Make Constructions 和 更新 Constructions 在 View 中的大小分辨率、缩进和空间分配。为压缩和宽模式保存不同的布局。

### 限制和住宿

一,表达主轴和缩进,将组团复杂的相互制约分解为巢式容器.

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

比较屏幕的窄宽版本.

[示例参考](/zh-hans/libraries/layout/)

### 动态制约和调整规模

将布局切换到约定的窗口镜头。如果几何图形是动画,则将转换时间分开。

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**检查修改**

转动设备并检查新布局的阈值通过何方.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查date=中的日期值 (帮助) 大文本,不同宽度,方向和键盘边界之间的过渡.

## FFCrate 支持的功能

对于树枝之间的任意限制,需要明确的维度计算或本土代表适配器.

[FFCrate 文档](/zh-hans/libraries/layout/) · [主要来源](https://snapkit.github.io/SnapKit/)
