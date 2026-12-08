# Rive → FFCrate 单倍径

图书馆 · 需要增加

1,275颗恒星 GitHub ^ 2026-12-04. [指标来源](https://github.com/rive-app/rive-runtime) 原始运行时间

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Rive artboard, triggers, inputs` | Enum 状态、 运动、 团队 |
| `.riv assets, mesh, runtime` | 矢量波斯或后退视频 |

## 移植步骤

删除艺术板、 状态机器和输入的列表。 对于简单的场景, 移动轮廓、 Motion 和输入的过渡图。 对于复杂的, 继续导出到可核查的格式以及状态合同 。

### 国家机器参数

突出显示过渡输入和等待规则。对于交互式资产,请确认后端或向Scene传输简单状态。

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

在活动动画中给出触发器,并比较过渡.

### 出口和储备资源

基本视觉情景表达 Motion. 复杂成分的交互作用,可节省适配器,静态或视频回落分别商定.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**检查修改**

检查视觉框架和可接受的行为下线.

## 验证结果

请检查date=中的日期值 (帮助) 多个输入的切换,取消时的前帧以及图案大小的稳定性.

## FFCrate 支持的功能

导入 .riv 和 Rive 编辑器/运行时间集成不可用 。

[FFCrate 文档](/zh-hans/libraries/animation/) · [主要来源](https://github.com/rive-app/rive-runtime)
