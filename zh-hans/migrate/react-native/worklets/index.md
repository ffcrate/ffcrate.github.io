# 反应原生工作 → FFCrate

· 部分报道

14,081,926 npm ^ 反应-内置-工作下载 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | 注册的程序和工作表 |
| `scheduleOnRN, runtime lifecycle` | 运行(_W) |

## 移植步骤

将工作文件夹机构重写为由流拥有的数据决定的函数。将复制的信件传递给您, 并分别定义取消、 关闭和终止事件。

### 地物、工人和有效载荷

将计算重写为一个相对于已转移值的函数。程序标识符在主机注册中指定 。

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

从两个副本中运行,并检查事件是否与想要的密钥相符.

[示例参考](/zh-hans/libraries/hooks/#api)

### 完成、进展和取消

进程进度/ 成功/ 失败/ 取消。 一旦屏幕关闭, 拒绝延迟启动的 ID 响应 。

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

创建第二次运行并最后交付第一个结果.

## 验证结果

取消长任务,在回答前关闭屏幕,并检查下一轮运行是否使用新的标识符.

## FFCrate 支持的功能

流集和共享值取决于主机. JS代码和捕获的对象不导入.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://docs.swmansion.com/react-native-worklets/)
