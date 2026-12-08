# Tauri壳/侧车 FFCrate

库 需要适配器

828,634 npm ^ @tauri-apps/plugin-shell 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell) (中文(简体) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Command.create, shell permissions` | 类型许可清单和有效载荷核查 |
| `Child, stdout events, kill` | 有限信息工作者和停止 |

## 移植步骤

发明命令和生命周期侧车。为应用程序任务选择工作板,与主机单独保留一个进程,并使用已键入的允许列表协议。

### 命令和可核查参数

允许给操作以明确的类型和参数。 将侧式车的执行留给本地应用程序适配器。 Name

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

发送不熟悉的方法和错误类型的值.

### 流程、取消和寿命

将进程与操作和所有者链接起来。关闭窗口时,单独限制输出大小和完成方法。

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

在活动过程中关闭窗口, 检查是否没有延迟更新.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查access-date=中的日期值 (帮助) 侧车关闭,超时,重新启动,并拒绝出乎意料的参数.

## FFCrate 支持的功能

在FFCrate中,并不存在与Tauri兼容的常见插件API命令和侧车交付.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://v2.tauri.app/plugin/shell/)
