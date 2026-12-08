# Qt 图 — FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts 和 已编制序列 |
| `GraphsView gestures, Q3D scatter` | 2D 图表或 GPU 适配器 |

## 移植步骤

附加序列、轴、签名和用户选择到 ffcrate-chart 类型。从组件树中删除点集合。

### 系列、轴和传奇

将序列的ID,签名和范围从图表转移到模型中. 在调用渲染前准备点.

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

将范围与负点和空数系列进行比较.

### 选择、旋转和线索

将选择和 pan/ zoom 保存为单独的动作。 将 3D 视图保存在一个专门的渲染后 。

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

检查命中测试并取消边缘移动.

[示例参考](/zh-hans/components/gesture-detector/)

## 验证结果

比较范围,数据差距,徘徊性能,和系列长度.

## FFCrate 支持的功能

对于三维图和专用的Qt荫影,提供自己的表面.

[FFCrate 文档](/zh-hans/api/#ffcrate-charts) · [主要来源](https://doc.qt.io/qt-6/qtgraphs-index.html)
