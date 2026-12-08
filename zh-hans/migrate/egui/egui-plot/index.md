# egui_plot → FFCrate 数据

· 部分报道

494 GitHub星等于2026-12-04. [指标来源](https://github.com/emilk/egui_plot) (英语).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts 和 已编制序列 |
| `PlotUi, PlotBounds, allow_zoom` | 手势探测器、图形参数、工具提示 |

## 移植步骤

将序列,视图port,缩放到ffcrate-charts中. 将snap/hover和传说放入事件,映射坐标系统.

### 系列、轴和签名

淡化稳定序列 ID 和当前轴设置。在计算和过滤域模型后,将数字传送到图表中。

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

比较点顺序,范围,和数据断层行为.

### 泛、缩放和工具提示

设置比例尺/ 翻译和滚动兼容性的规则。 签名格式与比例尺和本地化绑定 。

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

检查车轮/拖车,重置和空域.

[示例参考](/zh-hans/components/gesture-detector/)

## 验证结果

检查范围边界的值,即时精确度,放大度,重置度,NaN和长序列.

## FFCrate 支持的功能

图形类型和GPU性能需要与用户的准确情景进行比较.

[FFCrate 文档](/zh-hans/api/#ffcrate-charts) · [主要来源](https://docs.rs/egui_plot/latest/egui_plot/)
