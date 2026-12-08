# JavaFX / OpenJFX → FFCrate 存档副本.

UI-tulkit − 部分涂层

3,315 GitHub 星等为2026-12-04. [指标来源](https://github.com/openjdk/jfx).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | 工作、行动和进展 |

## 移植步骤

将 FXML 控制器转换成 Scene, 属性/ 绑定为可计算值和事件, 可观察列表为按键行。 选择 JavaFX CSS 和场景转换 。

### FXML, 装订和控制

从 FXML 控制器中提取状态。 强制属性和子内容会传送到屏幕函数 。

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

检查模式中没有子元素和完成的版本.

### UI 流和同步任务

计算是非阶段的。 进度和结果应用到 UI 处理器中, 取消属于操作实例 。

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

在重手术和窗口关闭时检查条目.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查原始焦点所有者,大小计算,阶段模式,以及编辑事件顺序.

## FFCrate 支持的功能

FXML 启动器和 JavaFX 场景图不包含在 FFCrate 中.

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://openjfx.io/openjfx-docs/)
