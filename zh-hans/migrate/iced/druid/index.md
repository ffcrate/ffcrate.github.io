# Druid / Piet → FFCrate (英语).

框架 需要适配器

9,695 GitHub星等为2026-12-04. [指标来源](https://github.com/linebender/druid).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Data, Lens, WidgetPod` | 场景、范围和明确投入 |
| `PaintCtx, Env, LifeCycle` | 图形、 颜色调色器和效果 |

## 移植步骤

如果一个项目在历史上使用Druid,请选择Data/Lens和Widget生命周期. Match 镜头到模型地址,Piet Painter 到 Canvas.

### 数据、 镜头和部件Pod

将 Lens 投影传输为读函数和写入动作。 确定子树 ID , 不论值如何 。

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**检查修改**

当一个字段更新时,另一个面板保持其状态.

### 派特、信封和生命周期

将主题转换成角色,尽可能将操作绘制成节点和矢量资源,拍摄所期望的生命周期实际和适配器.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**检查修改**

比较主题,绘图和资源发布.

[示例参考](/zh-hans/libraries/theme/)

## 验证结果

请检查date=中的日期值 (帮助) 巢状结构,焦点,剪辑和IME的变化.

## FFCrate 支持的功能

德鲁伊和特长派特的后端不包含在运行时间中.

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://github.com/linebender/druid)
