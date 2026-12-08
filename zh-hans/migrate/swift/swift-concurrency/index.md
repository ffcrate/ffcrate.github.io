# Swift 货币 FFCrate

APIs 和标准需要适应器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Task, TaskGroup, @MainActor` | 团队和工作间 |
| `AsyncStream, withTaskCancellationHandler` | Store 信号和操作生成 |

## 移植步骤

与 Rust 任务所有者匹配演员隔离和结构化取消。 Pass 拥有快照。 UI 通过主机事件向前突变部分 。

### 任务、 主角和取消

将计算结果和结果的应用分开。在任务中,传输想要拥有的数据,读取UI区域的结果。

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

离开时取消组并打开新副本.

[示例参考](/zh-hans/libraries/hooks/#api)

### 同步序列和晚期结果

组织图像流和终止规则,将取消运输与过滤后期事件分开。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

取消后,响应不会改变其他屏幕的状态.

## 验证结果

关闭父程序时检查取消, 同时请求, 并且没有对已销毁的场景进行背景更新 。

## FFCrate 支持的功能

角色和任务组 Swift 不执行在 Rust 中。每个任务的语义由边界定义 。

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
