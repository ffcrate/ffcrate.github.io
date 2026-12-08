# 可编译建筑 ^ FFCrate

· 部分报道

15,047 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/pointfreeco/swift-composable-architecture) (中文(中国大陆) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Reducer, StoreOf, Action` | 型号和纯减量 |
| `@Dependency, TestStore, Effect.cancel` | 服务和受控制的小组 |

## 移植步骤

匹配减速器、 动作和状态与输入的更新。 对于范围商店, 定义事件从儿童场景的传输, 通过 ID 使效果明确取消命令 。

### 国家、行动和减少排放

保存动作的集合并分解状态区域。 输出效果在应用程序命令中 。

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

在两个执行中运行一个动作序列.

### 依赖、 测试存储和取消

外部源替换为测试执行 。 对于可逆效果, 取消女儿区域初始化时设定 ID 和 规则 。

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**检查修改**

取消后检查条件并重新启动.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

重放原始的TestStore track,通过ID取消和冲突两个答案.

## FFCrate 支持的功能

TCA依赖性比值和宏观测必须与服务和图像匹配.

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://github.com/pointfreeco/swift-composable-architecture)
